# ShopFlow por dentro: um tour pelos microsserviços

Este documento é um passeio didático pelos **6 microsserviços** do ShopFlow — um backend de e-commerce **orientado a eventos**, onde um pedido é processado por uma **SAGA orquestrada** sobre Apache Kafka. A ideia não é só descrever *o que* cada serviço faz, mas ensinar *por que* as peças foram montadas assim: por que separar em serviços, por que conversar por eventos, como um serviço se mantém desacoplado dos outros e quais padrões (idempotência, compensação, DLT) fazem tudo isso ser confiável. Ao final você deve conseguir ler o fluxo de um pedido de ponta a ponta e reconhecer os padrões em qualquer serviço.

Este doc é **autocontido** para uma primeira leitura, mas linka os aprofundamentos: a [ARCHITECTURE.md](ARCHITECTURE.md) para o desenho completo da SAGA e dos contratos, os [ADRs](README.md#adrs) para o *porquê* de cada decisão, e a [API.md](API.md)/[DEVELOPMENT.md](DEVELOPMENT.md) para exercitar tudo na sua máquina.

## Índice

- [O mapa](#o-mapa)
- [Como os serviços conversam](#como-os-serviços-conversam)
- [Anatomia de um serviço (hexagonal em 5 min)](#anatomia-de-um-serviço-hexagonal-em-5-min)
- [order-service — o orquestrador da SAGA](#order-service--o-orquestrador-da-saga)
- [inventory-service — o estoque](#inventory-service--o-estoque)
- [payment-service — o pagamento](#payment-service--o-pagamento)
- [notification-service — a folha da SAGA](#notification-service--a-folha-da-saga)
- [api-gateway — a borda](#api-gateway--a-borda)
- [discovery-server — o catálogo](#discovery-server--o-catálogo)
- [Os padrões que fazem tudo funcionar](#os-padrões-que-fazem-tudo-funcionar)
- [Rode e explore você mesmo](#rode-e-explore-você-mesmo)
- [Resumo & próximos passos](#resumo--próximos-passos)

## O mapa

O ShopFlow é dividido em **quatro serviços de domínio** (que têm regra de negócio e banco próprio) e **dois serviços de infraestrutura** (borda e descoberta). Cada um é um app Spring Boot independente, um subprojeto Gradle no mesmo monorepo.

| Serviço | Responsabilidade | Porta | Produz (Kafka) | Consome (Kafka) |
|---|---|---|---|---|
| `api-gateway` | Ponto único de entrada; valida JWT na borda e roteia | 8080 | — | — |
| `discovery-server` | Service discovery (Eureka) | 8761 | — | — |
| `order-service` | **Orquestrador** da SAGA; dono do agregado `Order` | 8081 | `inventory.commands`, `payment.commands`, `order.events` (+ `inventory.events.DLT`, `payment.events.DLT`) | `inventory.events`, `payment.events` |
| `inventory-service` | Reserva/libera estoque | 8082 | `inventory.events` (+ `inventory.commands.DLT`) | `inventory.commands` |
| `payment-service` | Autoriza/estorna pagamento (PSP mock) | 8083 | `payment.events` (+ `payment.commands.DLT`) | `payment.commands` |
| `notification-service` | Consumidor terminal; "envia" notificações | 8084 | `order.events.DLT` | `order.events` |

```mermaid
flowchart TB
    C["Cliente<br/>(REST / Postman / testes)"] -->|HTTPS + JWT| GW["api-gateway :8080"]
    GW -.->|lb:// via Eureka| DS["discovery-server :8761"]
    O -.->|registra/descobre| DS
    I -.-> DS
    P -.-> DS
    N -.-> DS

    GW -->|/orders/**| O["order-service :8081"]
    GW -->|/stock/**| I["inventory-service :8082"]
    GW -->|/payments/**| P["payment-service :8083"]
    GW -->|/notifications/**| N["notification-service :8084"]

    O <-->|comandos / réplicas| K(("Apache Kafka<br/>(KRaft)"))
    I <--> K
    P <--> K
    K --> N

    O --- ODB[("orderdb")]
    I --- IDB[("inventorydb")]
    P --- PDB[("paymentdb")]
    N --- NDB[("notificationdb")]
```

**Por que microsserviços aqui?** Cada serviço tem *uma* responsabilidade de negócio, *um* banco e pode subir, escalar e falhar de forma independente. O estoque não sabe mapear JWT em papéis do jeito do pagamento; o pagamento não conhece as tabelas do estoque. Esse isolamento é o que permite evoluir e testar cada peça sozinha — mas cobra um preço: consistência deixa de ser um `COMMIT` local e vira um problema distribuído, resolvido pela SAGA.

**Por que event-driven?** Se o `order-service` chamasse `inventory` e `payment` por HTTP síncrono, ele ficaria acoplado à disponibilidade de ambos e travaria esperando respostas. Trocando para **comandos e eventos no Kafka**, o pedido é aceito imediatamente (`PENDING`) e a coordenação acontece de forma assíncrona e resiliente: se um participante estiver lento ou cair, a mensagem espera na partição e é processada quando ele voltar. O preço aqui é a **consistência eventual** e a necessidade de idempotência — temas das próximas seções.

## Como os serviços conversam

Há **duas fronteiras de comunicação** no ShopFlow, e entender a diferença é metade do aprendizado:

- **REST na borda (síncrono).** O cliente fala com o `api-gateway` por HTTP; o gateway roteia para o serviço certo. É por aqui que um pedido *entra* e que se *consulta* estado. Cada request carrega um JWT.
- **Kafka no miolo (assíncrono).** Uma vez dentro, os serviços **não** se chamam por HTTP: eles trocam mensagens por tópicos Kafka. É onde a SAGA vive.

E há **dois tipos de mensagem** no miolo:

| Tipo | Quem emite | Semântica | Exemplos (`type`) |
|---|---|---|---|
| **Comando** | O orquestrador (`order-service`) | "faça isto" — dirigido a um serviço | `ReserveStock`, `ProcessPayment`, `ReleaseStock` |
| **Evento / réplica** | O participante (inventory, payment) ou o próprio order | "isto aconteceu" — fato de negócio | `StockReserved`, `PaymentFailed`, `OrderConfirmed` |

Por convenção, comandos vão em tópicos `<domínio>.commands` e eventos em `<domínio>.events`.

### O envelope: um contrato de fio único

Toda mensagem — comando ou evento — viaja no **mesmo** envelope JSON, o `EventEnvelope`. Cada serviço tem sua própria cópia idêntica desse `record` no seu pacote.

*order-service/.../adapter/messaging/EventEnvelope.java*
```java
/**
 * Wire format for every message exchanged over Kafka (commands and events).
 *
 * <p>Serialized as a plain JSON object { eventId, type, orderId, occurredAt, payload } with
 * no Spring type-info headers, so producers and consumers stay decoupled from each other's Java
 * packages. payload is intentionally Object: the envelope is type-agnostic here, and
 * consumers convert it to a concrete DTO based on type.
 */
public record EventEnvelope(
		UUID eventId,
		String type,
		String orderId,
		Instant occurredAt,
		Object payload
) { }
```

Cinco campos formam o vocabulário da SAGA: `eventId` (para deduplicar), `type` (para rotear), `orderId` (a **chave de partição**, garantindo ordem por pedido), `occurredAt` (carimbo do domínio) e `payload` (os dados). Um `ReserveStock` na prática viaja assim:

```json
{
  "eventId": "0b6c…-f21a",
  "type": "ReserveStock",
  "orderId": "9d2e…-77c4",
  "occurredAt": "2026-07-04T12:00:03.145Z",
  "payload": { "orderId": "9d2e…-77c4", "items": [ { "productId": "…", "quantity": 2 } ] }
}
```

A lição central: `payload` é `Object` **de propósito** e a serialização é **JSON puro, sem os headers `__TypeId__`** que o Spring Kafka colocaria por padrão. Assim o produtor não exige que o consumidor conheça sua classe Java concreta de payload — o consumidor lê o campo `type` e converte para o DTO certo. É isso que mantém os serviços desacoplados: renomear uma classe de payload num serviço não quebra o outro. Ver [ADR-0003](adr/0003-kafka-spring-kafka-kraft.md).

Para o `type` nunca virar uma *string mágica* espalhada, os discriminadores ficam centralizados:

*order-service/.../adapter/messaging/MessageType.java*
```java
public final class MessageType {
	private MessageType() { }

	// Consumed (inventory.events / payment.events)
	public static final String STOCK_RESERVED = "StockReserved";
	public static final String STOCK_RESERVATION_FAILED = "StockReservationFailed";
	public static final String STOCK_RELEASED = "StockReleased";
	public static final String PAYMENT_AUTHORIZED = "PaymentAuthorized";
	public static final String PAYMENT_FAILED = "PaymentFailed";

	// Produced — commands (inventory.commands / payment.commands)
	public static final String RESERVE_STOCK = "ReserveStock";
	public static final String PROCESS_PAYMENT = "ProcessPayment";
	public static final String RELEASE_STOCK = "ReleaseStock";

	// Produced — events (order.events)
	public static final String ORDER_CREATED = "OrderCreated";
	// ... OrderConfirmed / OrderRejected / OrderCancelled
}
```

O publisher grava `MessageType.RESERVE_STOCK` e o listener faz `switch` sobre o mesmo valor — se produtor e consumidor divergissem numa letra, a mensagem cairia silenciosamente no `default`. Centralizar mata esse bug clássico de mensageria por strings.

### Database-per-service

Cada serviço de domínio é dono do seu banco: `orderdb`, `inventorydb`, `paymentdb`, `notificationdb`. Ninguém lê a tabela do outro — a única forma de um serviço saber de um fato de outro é por **evento**. Na prática de dev é uma única instância PostgreSQL com 4 bancos separados (custo de infra menor, isolamento lógico preservado). Ver [ADR-0004](adr/0004-database-per-service-postgresql.md).

*infra/init-db.sql*
```sql
-- Database-per-service: a single PostgreSQL instance, one database per domain service.
CREATE DATABASE orderdb;
CREATE DATABASE inventorydb;
CREATE DATABASE paymentdb;
CREATE DATABASE notificationdb;
```

## Anatomia de um serviço (hexagonal em 5 min)

Os quatro serviços de domínio seguem **arquitetura hexagonal (ports & adapters)** com layout horizontal. A regra de ouro: as dependências apontam **para dentro** (`adapter → application → domain`), e o núcleo (`domain` + `application`) **não conhece** HTTP, Spring, JPA nem Kafka. Ver [ADR-0001](adr/0001-arquitetura-hexagonal-horizontal.md) e o diagrama de camadas em [ARCHITECTURE.md](ARCHITECTURE.md#1-visão-geral-hexagonal).

O caminho de uma request no `order-service` atravessa as camadas assim:

`OrderController` (adapter web) → `PlaceOrderUseCase` (port in) → `PlaceOrderUseCaseImpl` (usecase) → `Order` (domain) → `OrderRepository`/`OrderCommandPublisher` (ports out) → adapters de persistência e Kafka.

O use case é a **porta de entrada da aplicação**: orquestra, mas não contém regra de negócio de domínio (essa mora no `Order`) nem sabe de tecnologia (só fala com *ports*).

*order-service/.../application/usecase/PlaceOrderUseCaseImpl.java*
```java
	@Override
	@Transactional
	public Order execute(PlaceOrderCommand command) {
		List<OrderItem> items = command.items().stream()
				.map(item -> new OrderItem(UUID.randomUUID(), item.productId(), item.quantity(), item.unitPrice()))
				.toList();
		Order order = Order.place(UUID.randomUUID(), command.customerId(), items, Instant.now());
		ensureValid(order);
		Order saved = repository.save(order);
		// Start the saga: announce the order, then ask inventory to reserve stock.
		eventPublisher.orderCreated(saved);
		commandPublisher.reserveStock(saved);
		meterRegistry.counter("shopflow.orders.placed").increment();
		return saved;
	}
```

Repare que ele depende de `OrderRepository`, `OrderEventPublisher` e `OrderCommandPublisher` — **interfaces**, nunca de `KafkaTemplate` ou JPA. Quem traduz "domínio" em "tópico Kafka" é o adapter de saída, e essa é a **fronteira port/adapter** mais instrutiva do projeto:

*order-service/.../adapter/messaging/out/OrderCommandPublisherImpl.java*
```java
	@Override
	public void reserveStock(Order order) {
		eventPublisher.publish(Topics.INVENTORY_COMMANDS, key(order), MessageType.RESERVE_STOCK, stockPayload(order));
	}

	@Override
	public void processPayment(Order order) {
		ProcessPaymentPayload payload = new ProcessPaymentPayload(order.id(), order.customerId(), order.totalAmount());
		eventPublisher.publish(Topics.PAYMENT_COMMANDS, key(order), MessageType.PROCESS_PAYMENT, payload);
	}

	// releaseStock(...) idem; key(order) = order.id().toString()
```

A porta `OrderCommandPublisher` fala em termos de domínio (`reserveStock(order)`); o coordenador da SAGA não sabe nada de tópicos. Este adapter traduz cada comando em `(tópico, key, type, payload)` e delega ao `EventPublisher` genérico, que conhece o envelope e o `KafkaTemplate`. É a dupla indireção clássica de ports & adapters.

## order-service — o orquestrador da SAGA

Este é o **coração transacional** do ShopFlow: dono do agregado `Order`, única porta REST de pedidos e o **orquestrador** da SAGA. Em vez de os serviços conversarem entre si (coreografia), é o `order-service` que emite comandos e reage às respostas, avançando a máquina de estados do pedido ou **compensando** quando algo falha. Ver [ADR-0002](adr/0002-saga-orquestrada.md).

### Endpoints REST

| Método | Rota | O que faz | Auth |
|---|---|---|---|
| `POST` | `/orders` | Cria pedido `PENDING`, dispara a SAGA (publica `OrderCreated` + comando `ReserveStock`), retorna `201` com header `Location` | JWT + papel de realm `CUSTOMER` |
| `GET` | `/orders/{id}` | Retorna o pedido ou `404` (RFC 7807) | JWT (qualquer request autenticado) |

### O domínio como máquina de estados

Antes do orquestrador, é preciso entender o `Order`: um `record` **imutável**, sem qualquer import de Spring/JPA/Kafka. Os estados são `PENDING → STOCK_RESERVED → PAID → CONFIRMED`, com os ramos terminais `REJECTED` e `CANCELLED`. Cada transição valida o estado de origem e devolve uma **nova instância**.

*order-service/.../domain/model/Order.java*
```java
	public static Order place(UUID id, UUID customerId, List<OrderItem> items, Instant createdAt) {
		BigDecimal totalAmount = items.stream()
				.map(item -> item.unitPrice().multiply(BigDecimal.valueOf(item.quantity())))
				.reduce(BigDecimal.ZERO, BigDecimal::add);
		return new Order(id, customerId, OrderStatus.PENDING, totalAmount, createdAt, List.copyOf(items));
	}

	/** PENDING → STOCK_RESERVED, after inventory confirms the reservation. */
	public Order markStockReserved() {
		return transitionTo(OrderStatus.STOCK_RESERVED, OrderStatus.PENDING, "markStockReserved");
	}

	// markPaid(): STOCK_RESERVED → PAID   |   confirm(): PAID → CONFIRMED
	// reject():   PENDING → REJECTED      |   cancel():  STOCK_RESERVED → CANCELLED

	private Order transitionTo(OrderStatus target, OrderStatus required, String transition) {
		if (status != required) {
			throw new InvalidOrderStateException(id, status, transition);
		}
		return new Order(id, customerId, target, totalAmount, createdAt, items);
	}
```

Isso é o que dá segurança à SAGA: se uma réplica chegar **fora de ordem**, a transição falha com `InvalidOrderStateException` em vez de corromper o pedido. A regra de negócio (cálculo do total, snapshot de preços em `place`) mora no domínio, não no use case.

### O coordenador: avançar e compensar

Cada réplica do inventory/payment segue a mesma receita: carregar o pedido, aplicar uma transição de domínio e publicar o próximo passo.

*order-service/.../application/usecase/OrderSagaCoordinator.java*
```java
	@Override
	public void onStockReserved(UUID orderId) {
		advance(orderId, "StockReserved", order -> {
			Order reserved = order.markStockReserved();
			repository.save(reserved);
			commandPublisher.processPayment(reserved);
		});
	}

	@Override
	public void onPaymentAuthorized(UUID orderId) {
		advance(orderId, "PaymentAuthorized", order -> {
			Order confirmed = order.markPaid().confirm();
			repository.save(confirmed);
			eventPublisher.orderConfirmed(confirmed);
			meterRegistry.counter("shopflow.saga.outcome", "outcome", "confirmed").increment();
		});
	}

	@Override
	public void onPaymentFailed(UUID orderId) {
		advance(orderId, "PaymentFailed", order -> {
			Order cancelled = order.cancel();
			repository.save(cancelled);
			commandPublisher.releaseStock(cancelled);   // COMPENSAÇÃO
			eventPublisher.orderCancelled(cancelled);
			meterRegistry.counter("shopflow.saga.outcome", "outcome", "cancelled").increment();
		});
	}

	private void advance(UUID orderId, String replyType, Consumer<Order> step) {
		Optional<Order> found = repository.findById(orderId);
		if (found.isEmpty()) {
			log.warn("Ignoring {} for unknown order {}", replyType, orderId);
			return;
		}
		try {
			step.accept(found.get());
		} catch (InvalidOrderStateException e) {
			log.warn("Ignoring out-of-order/duplicate {} for order {} in status {}", replyType, orderId,
					e.currentStatus());
		}
	}
```

Três lições aqui:

- **`onPaymentAuthorized`** é o caminho feliz terminal: `markPaid().confirm()` + `OrderConfirmed`.
- **`onPaymentFailed`** é a **compensação da SAGA**: cancela o pedido e emite `releaseStock` para desfazer a reserva de estoque já feita. Note a **assimetria** — uma falha *de estoque* (`onStockReservationFailed`) apenas **rejeita** o pedido, porque nada foi reservado; já uma falha *de pagamento* precisa **compensar** antes de cancelar.
- O helper `advance()` tem um `catch` **propositalmente estreito**: só `InvalidOrderStateException` (transição ilegal = duplicata/fora de ordem) vira um no-op idempotente. Qualquer outra exceção **propaga** (rollback + DLT), para não "engolir" bugs reais.

### Os listeners de réplica

Os adapters de entrada são **deliberadamente finos**: nenhuma regra de negócio, nenhum parsing. Só idempotência + roteamento por `type`.

*order-service/.../adapter/messaging/in/StockReplyListener.java*
```java
	@KafkaListener(topics = Topics.INVENTORY_EVENTS)
	public void onMessage(EventEnvelope envelope) {
		idempotency.processOnce(envelope.eventId(), Consumers.STOCK_REPLY, () -> route(envelope));
	}

	private void route(EventEnvelope envelope) {
		UUID orderId = UUID.fromString(envelope.orderId());
		switch (envelope.type()) {
			case MessageType.STOCK_RESERVED -> useCase.onStockReserved(orderId);
			case MessageType.STOCK_RESERVATION_FAILED -> useCase.onStockReservationFailed(orderId);
			case MessageType.STOCK_RELEASED -> useCase.onStockReleased(orderId);
			default -> log.warn("Ignoring unhandled inventory event type '{}' for order {}", envelope.type(), orderId);
		}
	}
```

O `PaymentReplyListener` é gêmeo (consome `payment.events`, roteia `PaymentAuthorized`/`PaymentFailed`). Note que `UUID.fromString` num `orderId` malformado lança `IllegalArgumentException` — marcada como **não-recuperável** e mandada direto ao DLT. O `StockReleased` de volta é só *acknowledgment* (tratado por `onStockReleased`): a compensação já terminou, então `onStockReleased` só loga.

### O fluxo, em um diagrama enxuto

O caminho feliz e a compensação, resumidos (o diagrama completo, com `notification-service` e a máquina de estados, está em [ARCHITECTURE.md](ARCHITECTURE.md#3-fluxo-da-saga)):

```mermaid
sequenceDiagram
    autonumber
    participant O as order-service
    participant I as inventory-service
    participant P as payment-service

    Note over O: POST /orders → Order PENDING
    O->>I: ReserveStock (inventory.commands)
    I-->>O: StockReserved (inventory.events)
    Note over O: PENDING → STOCK_RESERVED
    O->>P: ProcessPayment (payment.commands)

    alt pagamento autorizado
        P-->>O: PaymentAuthorized
        Note over O: → PAID → CONFIRMED · OrderConfirmed
    else pagamento recusado
        P-->>O: PaymentFailed
        Note over O: → CANCELLED · OrderCancelled
        O->>I: ReleaseStock (compensação)
        I-->>O: StockReleased (ack)
    end
```

## inventory-service — o estoque

O `inventory-service` é um **participante** da SAGA: não orquestra nada. Reage aos comandos que o `order-service` publica em `inventory.commands` e responde em `inventory.events`. Para cada comando emite exatamente uma resposta, e é dono das tabelas `stock_items` (available/reserved por produto) e `stock_reservations` (uma linha por linha de pedido, com status `RESERVED`/`RELEASED`/`FAILED` — trilha de auditoria e fonte da verdade na compensação).

### Endpoints REST (back-office)

| Método | Rota | O que faz | Auth |
|---|---|---|---|
| `GET` | `/stock` | Lista o nível (available/reserved) de todos os produtos | JWT + papel `ADMIN` |
| `GET` | `/stock/{productId}` | Estoque de um produto, ou `404` | JWT + papel `ADMIN` |

### O domínio: reserve/release imutáveis

*inventory-service/.../domain/model/StockItem.java*
```java
	/** Whether quantity units can be reserved from the currently available stock. */
	public boolean canReserve(int quantity) {
		return available >= quantity;
	}

	public StockItem reserve(int quantity) {
		if (available < quantity) {
			throw new InsufficientStockException(productId, quantity, available);
		}
		return new StockItem(productId, available - quantity, reserved + quantity);
	}

	public StockItem release(int quantity) {
		if (reserved < quantity) {
			throw new IllegalStockReleaseException(productId, quantity, reserved);
		}
		return new StockItem(productId, available + quantity, reserved - quantity);
	}
```

`reserve` move unidades de `available` para `reserved`; `release` faz o inverso (compensação). O `canReserve` deixa o caso de uso validar **tudo-ou-nada** sem lançar exceção no caminho esperado.

### A reserva: tudo-ou-nada + idempotência por estado

*inventory-service/.../application/usecase/ReserveStockUseCaseImpl.java*
```java
	@Override
	@Transactional
	public void execute(StockCommand command) {
		UUID orderId = command.orderId();

		List<StockReservation> existing = reservationRepository.findByOrderId(orderId);
		if (existing.stream().anyMatch(r -> r.status() == ReservationStatus.RESERVED)) {
			eventPublisher.stockReserved(orderId);              // já reservado: republica a resposta
			return;
		}
		if (existing.stream().anyMatch(r -> r.status() == ReservationStatus.FAILED)) {
			eventPublisher.stockReservationFailed(orderId);     // já falhou: republica a resposta
			return;
		}

		// Validate every line before applying any change (all-or-nothing).
		List<StockItem> toReserve = new ArrayList<>();
		for (StockCommand.Item item : command.items()) {
			Optional<StockItem> stock = stockRepository.findByProductId(item.productId());
			if (stock.isEmpty() || !stock.get().canReserve(item.quantity())) {
				recordFailure(command);                         // grava reservas FAILED (auditoria)
				eventPublisher.stockReservationFailed(orderId);
				meterRegistry.counter("shopflow.reservations.outcome", "outcome", "failed").increment();
				return;
			}
			toReserve.add(stock.get());
		}

		for (int i = 0; i < command.items().size(); i++) {
			StockCommand.Item item = command.items().get(i);
			stockRepository.save(toReserve.get(i).reserve(item.quantity()));
			reservationRepository.save(
					StockReservation.reserve(UUID.randomUUID(), orderId, item.productId(), item.quantity()));
		}
		eventPublisher.stockReserved(orderId);
		meterRegistry.counter("shopflow.reservations.outcome", "outcome", "reserved").increment();
	}
```

Três lições no núcleo da participação na SAGA:

1. **Tudo-ou-nada**: valida-se **todas** as linhas antes de aplicar qualquer mudança; na primeira falha grava-se reservas `FAILED` (auditoria, sem tocar no estoque) e publica-se `StockReservationFailed`.
2. **Idempotência de negócio por estado**: antes de tudo, se o pedido já tem reservas `RESERVED` ou `FAILED`, apenas **republica** a resposta correta — defesa contra re-entrega complementar ao ledger de `eventId`.
3. **O próprio caso de uso publica sua resposta** (espelhando o coordenador do order-service), mantendo o listener fino.

### A compensação: liberar o reservado

*inventory-service/.../application/usecase/ReleaseStockUseCaseImpl.java*
```java
	@Override
	@Transactional
	public void execute(StockCommand command) {
		UUID orderId = command.orderId();

		List<StockReservation> reserved =
				reservationRepository.findByOrderIdAndStatus(orderId, ReservationStatus.RESERVED);
		for (StockReservation reservation : reserved) {
			StockItem stock = stockRepository.findByProductId(reservation.productId())
					.orElseThrow(() -> new StockItemNotFoundException(reservation.productId()));
			stockRepository.save(stock.release(reservation.quantity()));
			reservationRepository.save(reservation.release());
		}
		eventPublisher.stockReleased(orderId);
		meterRegistry.counter("shopflow.reservations.outcome", "outcome", "released").increment();
	}
```

O ponto de aprendizado é a **idempotência da compensação**: quando não há nenhuma reserva `RESERVED` (já liberado, ou pedido desconhecido), o laço simplesmente não roda e **mesmo assim** `StockReleased` é publicado. Assim uma re-entrega do `ReleaseStock` nunca falha e a saga sempre recebe o *ack* de que a compensação terminou.

O `StockCommandListener` (não repetido aqui) é o gêmeo do `StockReplyListener`: `@KafkaListener` em `inventory.commands`, `processOnce` + `switch` por `MessageType` (`ReserveStock`/`ReleaseStock`), convertendo o payload em `StockCommand`. Um `seed` de estoque inicial (`StockSeederRunner`) roda no startup sob o profile `seed`, inserindo produtos que ainda não existem (idempotente).

## payment-service — o pagamento

Outro **participante** da SAGA, responsável por autorizar (e, quando compensado, estornar) o pagamento. Reage a `payment.commands`, consulta um PSP simulado, persiste o `Payment` (`AUTHORIZED`/`FAILED`/`REFUNDED`) e responde em `payment.events`.

### Endpoint REST

| Método | Rota | O que faz | Auth |
|---|---|---|---|
| `GET` | `/payments/{orderId}` | Retorna o pagamento do pedido, ou `404` | JWT (qualquer role do realm) |

### O PSP mock controlável

O adapter que implementa a porta `PaymentGateway` isola o mundo externo (um PSP real) atrás de uma interface framework-agnóstica.

*payment-service/.../adapter/psp/MockPaymentGateway.java*
```java
	@Override
	public PaymentDecision authorize(UUID orderId, BigDecimal amount) {
		if (approves(amount)) {
			return PaymentDecision.approved(reference("PSP"));
		}
		return PaymentDecision.declined(reference("PSP"),
				"Declined by PSP mock (mode=" + properties.getMode() + ", amount=" + amount + ")");
	}

	@Override
	public PaymentDecision refund(UUID orderId, String providerRef, BigDecimal amount) {
		return PaymentDecision.approved(reference("PSP-REFUND"));
	}

	private boolean approves(BigDecimal amount) {
		return switch (properties.getMode()) {
			case APPROVE_ALL -> true;
			case DECLINE_ALL -> false;
			case DECLINE_ABOVE_THRESHOLD -> amount.compareTo(properties.getDeclineThreshold()) < 0;
		};
	}
```

A decisão é **determinística** e controlada por `PspProperties`. O modo default `DECLINE_ABOVE_THRESHOLD` faz o **próprio valor do pedido** decidir o desfecho (`amount >= 1000.00` é recusado), então uma única instância produz tanto aprovações quanto recusas — perfeito para exercitar os dois ramos da SAGA em teste.

### Autorização com idempotência por estado

*payment-service/.../application/usecase/AuthorizePaymentUseCaseImpl.java*
```java
	@Override
	@Transactional
	public void execute(PaymentCommand command) {
		UUID orderId = command.orderId();

		Optional<Payment> existing = paymentRepository.findByOrderId(orderId);
		if (existing.isPresent()) {
			republishExisting(orderId, existing.get());   // redelivery: não cobra de novo
			return;
		}

		PaymentDecision decision = paymentGateway.authorize(orderId, command.amount());
		if (decision.approved()) {
			paymentRepository.save(
					Payment.authorized(UUID.randomUUID(), orderId, command.amount(), decision.providerRef()));
			eventPublisher.paymentAuthorized(orderId);
			meterRegistry.counter("shopflow.payments.outcome", "outcome", "authorized").increment();
		} else {
			paymentRepository.save(
					Payment.failed(UUID.randomUUID(), orderId, command.amount(), decision.providerRef()));
			eventPublisher.paymentFailed(orderId);
			meterRegistry.counter("shopflow.payments.outcome", "outcome", "failed").increment();
		}
	}

	private void republishExisting(UUID orderId, Payment payment) {
		switch (payment.status()) {
			case AUTHORIZED -> eventPublisher.paymentAuthorized(orderId);
			case FAILED -> eventPublisher.paymentFailed(orderId);
			case REFUNDED -> log.info("ProcessPayment redelivered for already-refunded order {}; ignoring", orderId);
		}
	}
```

De novo o padrão em **duas camadas**: além do dedup por `eventId` no listener, uma guarda de **estado** (`findByOrderId` + `republishExisting`) garante que um redelivery de um pedido já processado **reemite** a resposta coerente sem cobrar de novo no PSP.

### A compensação: estorno guiado pelo estado persistido

*payment-service/.../application/usecase/RefundPaymentUseCaseImpl.java*
```java
	@Override
	@Transactional
	public void execute(PaymentCommand command) {
		UUID orderId = command.orderId();

		Optional<Payment> existing = paymentRepository.findByOrderId(orderId);
		if (existing.isEmpty()) {
			return;                                           // nada a estornar
		}

		Payment payment = existing.get();
		switch (payment.status()) {
			case REFUNDED -> eventPublisher.paymentRefunded(orderId);      // idempotente: só reemite o ack
			case AUTHORIZED -> {
				PaymentDecision decision = paymentGateway.refund(orderId, payment.providerRef(), payment.amount());
				paymentRepository.save(payment.refund());                  // AUTHORIZED → REFUNDED
				eventPublisher.paymentRefunded(orderId);
				meterRegistry.counter("shopflow.payments.outcome", "outcome", "refunded").increment();
			}
			case FAILED -> log.warn("RefundPayment for a failed payment of order {}; nothing to refund", orderId);
		}
	}
```

O `Payment` persistido é a fonte da verdade e o `switch` cobre todos os estados: `AUTHORIZED` estorna de fato; `REFUNDED` apenas reemite o *ack*; `FAILED`/inexistente é no-op. A transição `refund()` no domínio protege o invariante (só `AUTHORIZED → REFUNDED`, senão `IllegalPaymentStateException`).

> **Nota de escopo:** `RefundPayment`/`PaymentRefunded` está **totalmente implementado** e coberto por testes de integração, mas o `order-service` **ainda não emite** `RefundPayment` no fluxo atual (é trabalho da Fase 3 no [PROGRESS.md](PROGRESS.md)). A compensação de estoque (`ReleaseStock`) já é o suficiente para o MVP.

## notification-service — a folha da SAGA

Um **consumidor terminal**: não orquestra, não emite comandos/réplicas. Apenas escuta os fatos de ciclo de vida do pedido em `order.events` (`OrderCreated`, `OrderConfirmed`, `OrderRejected`, `OrderCancelled`) e, para cada um, registra uma notificação e faz um "envio" simulado (uma linha de log). É onde o resultado da SAGA se torna visível para o cliente. Por não publicar eventos, adota um **layout hexagonal enxuto**: listener de entrada + use cases + persistência + REST de consulta (sem `messaging/out`).

| Método | Rota | O que faz | Auth |
|---|---|---|---|
| `GET` | `/notifications` | Lista todas as notificações (mais recentes primeiro) | JWT |
| `GET` | `/notifications/{orderId}` | Notificações de um pedido | JWT |

*notification-service/.../adapter/messaging/in/OrderEventListener.java*
```java
	@KafkaListener(topics = Topics.ORDER_EVENTS)
	public void onMessage(EventEnvelope envelope) {
		idempotency.processOnce(envelope.eventId(), Consumers.ORDER_EVENT, () -> route(envelope));
	}

	private void route(EventEnvelope envelope) {
		NotificationType type = toNotificationType(envelope.type());
		if (type == null) {
			log.warn("Ignoring unhandled order event type '{}' for order {}", envelope.type(), envelope.orderId());
			return;
		}
		OrderEventPayload payload = objectMapper.convertValue(envelope.payload(), OrderEventPayload.class);
		recordNotificationUseCase.execute(
				new NotificationCommand(payload.orderId(), payload.customerId(), type, payload.totalAmount()));
	}
```

O use case é minimal e honesto sobre o que é simulado — a mensagem humana vem do próprio enum de domínio (`type().message(...)`), e o "canal de envio" é uma linha de log:

*notification-service/.../application/usecase/RecordNotificationUseCaseImpl.java*
```java
	@Override
	@Transactional
	public void execute(NotificationCommand command) {
		String message = command.type().message(command.orderId(), command.totalAmount());
		Notification notification = repository.save(
				Notification.create(command.orderId(), command.customerId(), command.type(), message, Instant.now()));
		// Mock "send": the notification channel is a log line.
		log.info("Notification sent [{}] for order {}: {}", notification.type(), notification.orderId(), message);
	}
```

Decisão consciente de acoplamento: o `OrderEventPayload` **duplica** o record do `order-service` em vez de compartilhar uma lib — o consumidor fica self-contained, ao custo de manter a cópia em sincronia.

## api-gateway — a borda

O único **ponto de entrada** do ShopFlow (porta 8080), sobre Spring Cloud Gateway reativo (WebFlux). Faz duas coisas: **autentica** cada request na borda (como OAuth2 Resource Server validando o JWT do Keycloak) e **roteia** para o serviço de domínio, resolvendo o destino via Eureka com load balancing (`lb://<serviço>`). Não tem banco, controllers nem lógica de negócio — é um proxy autenticado e stateless, **fora** do fluxo Kafka. Ver [SECURITY.md](SECURITY.md).

*api-gateway/.../config/SecurityConfig.java*
```java
	@Bean
	SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
		http
				.authorizeExchange(exchanges -> exchanges
						.pathMatchers("/actuator/**").permitAll()
						.anyExchange().authenticated())
				.oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
				.csrf(ServerHttpSecurity.CsrfSpec::disable);
		return http.build();
	}
```

*api-gateway/.../config/GatewayRoutesConfig.java*
```java
@Bean
RouteLocator gatewayRoutes(RouteLocatorBuilder builder) {
	return builder.routes()
			.route("order-service", r -> r.path("/orders/**").uri("lb://order-service"))
			.route("inventory-service", r -> r.path("/stock/**").uri("lb://inventory-service"))
			.route("payment-service", r -> r.path("/payments/**").uri("lb://payment-service"))
			.route("notification-service", r -> r.path("/notifications/**").uri("lb://notification-service"))
			.build();
}
```

Duas ideias-chave:

- **Autenticação na borda, autorização no serviço.** O gateway só valida se o JWT é **válido** (`anyExchange().authenticated()`); ele **não** checa papéis. O token `Bearer` é repassado inalterado, e cada serviço downstream reavalia o token e aplica a autorização por role (ex.: `CUSTOMER` no `POST /orders`, `ADMIN` no `/stock`).
- **Descoberta dinâmica.** `lb://order-service` aciona o Spring Cloud LoadBalancer, que resolve o nome lógico numa instância registrada no Eureka — sem hosts/portas fixas. O path bate 1:1 com o `@RequestMapping` de cada serviço, então **não há stripping de prefixo**. `/actuator/**` fica aberto de propósito, para health checks e scraping do Prometheus.

## discovery-server — o catálogo

O servidor **Eureka** (porta 8761): um catálogo central onde os serviços se registram ao subir e se localizam por nome lógico. É infra pura — sem domínio, sem Kafka, sem participar da SAGA — mas **habilita** que o gateway e os participantes se encontrem.

*discovery-server/.../DiscoveryServerApplication.java*
```java
@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServerApplication {
	public static void main(String[] args) {
		SpringApplication.run(DiscoveryServerApplication.class, args);
	}
}
```

*discovery-server/src/main/resources/application.yaml*
```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

A anotação `@EnableEurekaServer` já entrega registry, dashboard e API `/eureka/apps` — não há código de negócio. E como **esta é a instância servidora**, `register-with-eureka`/`fetch-registry` ficam em `false` (senão ela tentaria se registrar em si mesma). Os demais serviços fazem o oposto: apontam `defaultZone: http://localhost:8761/eureka`.

## Os padrões que fazem tudo funcionar

Estes quatro padrões transversais são o que dá **garantias** à SAGA sobre um transporte que, sozinho, só promete *at-least-once*. Ver [ADR-0005](adr/0005-idempotencia-e-dlt.md).

### 1. Consumo idempotente (inbox pattern)

Kafka entrega *pelo menos uma vez* — a mesma mensagem pode chegar duas vezes. Todo listener passa pelo `IdempotentMessageProcessor`, que roda o handler **no máximo uma vez** por `(eventId, consumer)`. O arquivo é idêntico em cada serviço.

*inventory-service/.../adapter/messaging/in/IdempotentMessageProcessor.java*
```java
	@Transactional
	public void processOnce(UUID eventId, String consumer, Runnable handler) {
		if (repository.existsByEventIdAndConsumer(eventId, consumer)) {
			log.debug("Skipping duplicate event {} already processed by {}", eventId, consumer);
			return;
		}
		handler.run();
		repository.save(new ProcessedMessage(eventId, consumer, Instant.now()));
	}
```

O ponto mais fino é o `@Transactional` **englobando tudo**: o marcador de dedup e as escritas de negócio do handler **commitam na mesma transação**. Se o handler falha, o rollback também apaga o marcador, então a mensagem **não** fica "processada sem efeito" e continua elegível para retry/DLT. A chave é **composta** — `(eventId, consumer)`, não só `eventId`:

*inventory-service/.../adapter/persistence/entity/ProcessedMessageEntity.java*
```java
@Entity
@Table(name = "processed_messages")
@IdClass(ProcessedMessageId.class)
public class ProcessedMessageEntity {

	@Id
	private UUID eventId;

	@Id
	@Column(length = 64)
	private String consumer;

	@Column(nullable = false)
	private Instant processedAt;
}
```

O discriminador `consumer` é **por-listener, não por-tópico** (ex.: `notification.order-event`). Isso permite *fan-out* futuro — dois listeners do mesmo evento mantêm linhas independentes — e sobrevive a um rename de tópico. A PK composta no banco é também o *backstop* de concorrência: um duplicado concorrente falha por violação de PK.

### 2. Envio transacional (outbox-lite)

O adapter de saída genérico difere o `send` para **depois do commit** quando há transação ativa:

*order-service/.../adapter/messaging/out/KafkaEventPublisher.java*
```java
	@Override
	public void publish(String topic, String key, String type, Object payload) {
		EventEnvelope envelope = new EventEnvelope(UUID.randomUUID(), type, key, Instant.now(), payload);
		if (TransactionSynchronizationManager.isSynchronizationActive()) {
			TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
				@Override
				public void afterCommit() {
					kafkaTemplate.send(topic, key, envelope);
				}
			});
		} else {
			kafkaTemplate.send(topic, key, envelope);
		}
	}
```

Isso mitiga o problema clássico de **dual-write** (banco + broker não são atômicos): o broker nunca vê um evento de um estado que depois sofre rollback, e uma re-entrega não observa um evento cujo marcador de dedup ainda não commitou. O envelope é montado **antes** (eager) para que `occurredAt` reflita quando o evento *aconteceu*, não quando o commit deu flush. O Transactional Outbox completo fica como trabalho futuro; este é o "mini-outbox sem tabela de outbox".

### 3. Ordenação por chave `orderId`

Todo `send` usa `key = orderId`. Como a chave define a partição, **todas** as mensagens de um mesmo pedido caem na mesma partição e são consumidas **em ordem**; pedidos diferentes se espalham pelas partições (paralelismo). Sem a chave, o Kafka usaria round-robin e a SAGA de um pedido poderia ser processada fora de ordem.

### 4. Produtor idempotente + DLT

O produtor é idempotente e o envelope viaja sem type-headers — ambos ligados no YAML (idêntico em order/inventory/payment):

*order-service/src/main/resources/application.yaml*
```yaml
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      acks: all
      retries: 3
      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5
        spring.json.add.type.headers: false
    consumer:
      group-id: order-service
      auto-offset-reset: earliest
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.use.type.headers: false
        spring.json.value.default.type: com.wastecoder.shopflow.order.adapter.messaging.EventEnvelope
```

`enable.idempotence=true` + `acks=all` + `retries=3` + `max.in.flight<=5` garantem que um retry de rede do produtor não grave a mensagem duas vezes na partição — e o conjunto **completo** importa (ligar só a flag com `acks` menor que `all` quebraria a garantia). Do lado do consumidor, o `ErrorHandlingDeserializer` faz uma mensagem venenosa virar `byte[]` em vez de derrubar o container em loop.

Quando o consumo falha mesmo assim, entra a rede de segurança: retry limitado + Dead Letter Topic.

*inventory-service/.../adapter/config/KafkaErrorHandlingConfig.java*
```java
	@Bean
	DefaultErrorHandler kafkaErrorHandler(ProducerFactory<Object, Object> producerFactory) {
		DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
				deadLetterTemplate(producerFactory),
				// Spring Kafka 4.0 changed the default suffix to "-dlt"; force the documented ".DLT" contract,
				// routing to the same partition number as the source record.
				(failedRecord, exception) -> new TopicPartition(failedRecord.topic() + ".DLT", failedRecord.partition()));
		DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, new FixedBackOff(1_000L, 3L));
		// A malformed command payload (ObjectMapper.convertValue) is deterministic — route straight to the DLT.
		handler.addNotRetryableExceptions(IllegalArgumentException.class);
		return handler;
	}
```

Três decisões instrutivas: (1) `FixedBackOff(1s, 3)` reprocessa até 3 vezes — retry **bloqueante**, que preserva a ordem na partição; (2) o sufixo é forçado para `.DLT` (o Spring Kafka 4.0 mudou o default para `-dlt`) e o registro vai para a **mesma partição** de origem; (3) erros **determinísticos** — payload malformado → `IllegalArgumentException` — são **não-retentáveis** e vão direto à DLT, porque re-tentar só travaria a partição sem resolver. Cada serviço **declara o próprio DLT** (`producer-owns-topic` aplicado ao dead letter): quem consome `inventory.events` é o `order-service`, então é *ele* quem provisiona `inventory.events.DLT`.

## Rode e explore você mesmo

O `docker-compose.yml` sobe **apenas a infraestrutura**; os 6 apps Spring rodam **no host** via `bootRun` (por isso os quatro serviços de domínio — order/inventory/payment/notification — definem `spring.docker.compose.enabled: false`; api-gateway e discovery-server não têm datasource nem a dependência spring-boot-docker-compose, então não declaram essa chave). No Windows, use `gradlew.bat`. Passo a passo completo em [DEVELOPMENT.md](DEVELOPMENT.md).

```bash
# 1. Infra em containers (postgres, kafka, kafka-ui, prometheus, grafana, zipkin, keycloak)
docker compose up -d

# 2. Eureka PRIMEIRO
./gradlew :discovery-server:bootRun

# 3. Depois os outros, cada um em seu terminal
./gradlew :api-gateway:bootRun
./gradlew :order-service:bootRun
./gradlew :inventory-service:bootRun
./gradlew :payment-service:bootRun
./gradlew :notification-service:bootRun

# Build + testes (unit + integração com Testcontainers + gates)
./gradlew build
```

Portas e bancos, num relance:

| Serviço | Porta | Banco | Observação |
|---|---|---|---|
| discovery-server | 8761 | — | Eureka; suba primeiro |
| api-gateway | 8080 | — | roteia via `lb://` |
| order-service | 8081 | `orderdb` | orquestrador |
| inventory-service | 8082 | `inventorydb` | profile `seed` ativo |
| payment-service | 8083 | `paymentdb` | PSP recusa `amount >= 1000.00` |
| notification-service | 8084 | `notificationdb` | consumidor terminal |

| Infra | Porta host | Para quê |
|---|---|---|
| PostgreSQL | 5432 | 4 bancos (database-per-service) |
| Kafka | 9092 (EXTERNAL) / 29092 (INTERNAL) | mensageria KRaft |
| Kafka UI | 8085 | inspecionar tópicos/mensagens |
| Prometheus / Grafana | 9090 / 3000 | métricas |
| Zipkin | 9411 | tracing distribuído |
| Keycloak | 8088 | emissor de JWT (realm `shopflow`) |

**Para acompanhar uma SAGA de ponta a ponta:** faça um `POST /orders` (walkthrough com `curl` em [API.md](API.md)); observe os tópicos e réplicas no **Kafka UI** (`:8085`), o trace distribuído no **Zipkin** (`:9411`) e o estado final consultando `GET /orders/{id}`. Para disparar a **compensação**, mande um pedido com total `>= 1000.00`: o pagamento é recusado, o pedido vai para `CANCELLED` e um `ReleaseStock` desfaz a reserva.

## Resumo & próximos passos

O que este tour cobriu:

- **6 serviços**, 4 de domínio (com banco próprio) e 2 de infra, comunicando-se por **REST na borda** e **Kafka no miolo**.
- Uma **SAGA orquestrada** onde o `order-service` emite comandos, reage a réplicas e **compensa** (`ReleaseStock`) quando o pagamento falha — com o domínio protegendo as transições via uma máquina de estados imutável.
- **Hexagonal** em cada serviço de domínio: núcleo livre de framework, comunicação só por *ports*, adapters nas bordas.
- Os padrões que dão confiabilidade sobre um transporte *at-least-once*: **idempotência (inbox)**, **outbox-lite (afterCommit)**, **ordenação por `orderId`**, **produtor idempotente** e **retry + DLT**.

Para aprofundar:

| Quero… | Vá para |
|---|---|
| O desenho completo da SAGA (sequência + máquina de estados) e contratos Kafka | [ARCHITECTURE.md](ARCHITECTURE.md) |
| O *porquê* de cada decisão | [ADR-0001](adr/0001-arquitetura-hexagonal-horizontal.md) · [0002](adr/0002-saga-orquestrada.md) · [0003](adr/0003-kafka-spring-kafka-kraft.md) · [0004](adr/0004-database-per-service-postgresql.md) · [0005](adr/0005-idempotencia-e-dlt.md) · [0006](adr/0006-problem-details-rfc7807.md) |
| Endpoints, erros (RFC 7807) e walkthrough | [API.md](API.md) |
| Rodar, buildar e CI/CD | [DEVELOPMENT.md](DEVELOPMENT.md) |
| Estratégia de testes (Testcontainers, Object Mother, gates) | [TESTS.md](TESTS.md) |
| Segurança (Keycloak, JWT, papéis por rota) | [SECURITY.md](SECURITY.md) |
| Métricas e tracing | [OBSERVABILITY.md](OBSERVABILITY.md) |