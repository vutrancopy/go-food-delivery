# HƯỚNG DẪN PHÁT TRIỂN - MICROSERVICES PROJECT

## Mục Lục

1. [Tổng Quan Kiến Trúc](#1-tổng-quan-kiến-trúc)
2. [Kiến Trúc Chi Tiết](#2-kiến-trúc-chi-tiết)
3. [Luồng Dữ Liệu (Data Flow)](#3-luồng-dữ-liệu-data-flow)
4. [Hướng Dẫn Thêm Tính Năng Mới](#4-hướng-dẫn-thêm-tính-năng-mới)
5. [Hướng Dẫn Chỉnh Sửa/Bảo Trì](#5-hướng-dẫn-chỉnh-sửabảo-trì)
6. [Best Practices](#6-best-practices)
7. [Testing Guidelines](#7-testing-guidelines)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Tổng Quan Kiến Trúc

### 1.1 Kiến Trúc Tổng Thể

Dự án được xây dựng dựa trên **Kiến trúc Microservices** với 3 services chính:

```
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway / Load Balancer              │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────▼──────┐    ┌────────▼─────┐    ┌─────────▼────────┐
│ Catalog Read │    │ Catalog Write│    │  Order Service   │
│   Service    │    │   Service    │    │                  │
│  (CQRS-R)    │    │  (CQRS-W)    │    │ (Event Sourcing) │
└──────────────┘    └──────────────┘    └──────────────────┘
        │                   │                     │
        │                   │                     │
┌───────▼──────┐    ┌───────▼──────┐    ┌────────▼─────────┐
│   MongoDB    │    │  PostgreSQL  │    │  EventStoreDB    │
│   + Redis    │    │              │    │  + MongoDB       │
└──────────────┘    └──────────────┘    └──────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │     RabbitMQ       │
                    │  (Message Broker)  │
                    └────────────────────┘
```

### 1.2 Các Services

#### **CatalogWriteService**
- **Mục đích**: Xử lý các thao tác ghi (Create, Update, Delete) cho sản phẩm
- **Database**: PostgreSQL
- **Pattern**: CQRS (Command side), DDD với AggregateRoot
- **Port**: 5001 (HTTP), 6001 (gRPC)

#### **CatalogReadService**
- **Mục đích**: Xử lý các thao tác đọc sản phẩm với hiệu suất cao
- **Database**: MongoDB (primary), Redis (cache)
- **Pattern**: CQRS (Query side)
- **Port**: 5002 (HTTP), 6002 (gRPC)

#### **OrderService**
- **Mục đích**: Quản lý đơn hàng
- **Database**: EventStoreDB (write), MongoDB + Elasticsearch (read)
- **Pattern**: CQRS + Event Sourcing
- **Port**: 5003 (HTTP), 6003 (gRPC)

### 1.3 Công Nghệ Stack

| Thành Phần | Công Nghệ | Mục Đích |
|------------|-----------|----------|
| **Language** | Go 1.24.2 | Ngôn ngữ chính |
| **Web Framework** | Echo | REST API endpoints |
| **DI Container** | Uber FX | Dependency Injection |
| **CQRS/Mediator** | go-mediatr | Command/Query handling |
| **Message Broker** | RabbitMQ | Async communication |
| **Event Store** | EventStoreDB | Event sourcing storage |
| **Write DB** | PostgreSQL | Relational data |
| **Read DB** | MongoDB | Document-based queries |
| **Cache** | Redis | High-speed caching |
| **Search** | Elasticsearch | Full-text search |
| **Observability** | OpenTelemetry + Jaeger/Zipkin | Distributed tracing |
| **Monitoring** | Prometheus + Grafana | Metrics & dashboards |
| **Logging** | Zap | Structured logging |
| **Validation** | go-playground/validator, ozzo-validation | Input validation |
| **Config** | Viper | Configuration management |
| **API Docs** | Swaggo/Swagger | API documentation |

---

## 2. Kiến Trúc Chi Tiết

### 2.1 Vertical Slice Architecture

Mỗi service được tổ chức theo **Vertical Slice Architecture** - nhóm code theo **tính năng** thay vì theo **layer kỹ thuật**:

```
internal/services/{service-name}/
├── cmd/                          # Application entry point
├── config/                       # Service configuration
├── internal/
│   └── {domain}/                # Ví dụ: products, orders
│       ├── features/            # ★ Tổ chức theo tính năng
│       │   ├── creatingproduct/
│       │   │   └── v1/
│       │   │       ├── create_product.go          # Command/Query
│       │   │       ├── create_product_handler.go  # Handler
│       │   │       ├── create_product_endpoint.go # HTTP endpoint
│       │   │       ├── dtos/                      # DTOs
│       │   │       └── events/                    # Domain/Integration events
│       │   ├── updatingproduct/
│       │   ├── deletingproduct/
│       │   └── gettingproducts/
│       ├── models/              # Domain models/aggregates
│       ├── data/                # Repositories
│       └── contracts/           # Interfaces
└── docs/                        # Swagger docs
```

**Lợi ích:**
- Mỗi feature độc lập, dễ phát triển song song
- Thêm feature mới không ảnh hưởng code cũ
- Dễ dàng tìm kiếm và bảo trì
- Giảm coupling giữa các features

### 2.2 CQRS (Command Query Responsibility Segregation)

#### **Command Side (Write)**

Trong `internal/pkg/core/cqrs/command.go` và `command_handler.go`:

```go
// Command - Đại diện cho một thao tác thay đổi trạng thái
type Command interface {
    Validate() error
}

// CommandHandler - Xử lý command và trả về kết quả
type CommandHandler[TCommand Command, TResponse any] interface {
    Handle(ctx context.Context, command TCommand) (TResponse, error)
}

// CommandHandlerVoid - Xử lý command không trả về giá trị
type CommandHandlerVoid[TCommand Command] interface {
    Handle(ctx context.Context, command TCommand) (*mediatr.Unit, error)
}
```

**Ví dụ Command:**

```go
// CreateProduct command
type CreateProduct struct {
    ProductID   uuid.UUID
    Name        string
    Description string
    Price       float64
    CreatedAt   time.Time
}

func (c *CreateProduct) Validate() error {
    return validation.ValidateStruct(c,
        validation.Field(&c.Name, validation.Required),
        validation.Field(&c.Price, validation.Min(0.0)),
    )
}
```

#### **Query Side (Read)**

Trong `internal/pkg/core/cqrs/query.go` và `query_handler.go`:

```go
// Query - Đại diện cho một thao tác đọc dữ liệu
type Query[TResponse any] interface {
    Validate() error
}

// QueryHandler - Xử lý query và trả về dữ liệu
type QueryHandler[TQuery Query[TResponse], TResponse any] interface {
    Handle(ctx context.Context, query TQuery) (TResponse, error)
}
```

**Ví dụ Query:**

```go
// GetProducts query
type GetProducts struct {
    *utils.ListQuery  // Chứa Page, Size, OrderBy
}

// GetProductsHandler
type GetProductsHandler struct {
    mongoRepository *repositories.MongoProductRepository
}

func (h *GetProductsHandler) Handle(ctx context.Context, query *GetProducts) (*utils.ListResult[*dtosV1.ProductDto], error) {
    products, err := h.mongoRepository.GetAllProducts(ctx, query.ListQuery)
    // Map và return
}
```

### 2.3 Event Sourcing (OrderService)

**Event Sourcing** lưu trữ tất cả các thay đổi như một chuỗi **events** thay vì chỉ lưu state hiện tại.

#### **Aggregate Root**

File `internal/pkg/core/domain/aggregate.go`:

```go
type AggregateRoot struct {
    *Entity
    originalVersion   int64
    uncommittedEvents []IDomainEvent  // Events chưa được commit
}

// Thêm domain event
func (a *AggregateRoot) AddDomainEvent(event IDomainEvent) error {
    a.uncommittedEvents = append(a.uncommittedEvents, event)
    return nil
}

// Lấy tất cả events chưa commit
func (a *AggregateRoot) GetUncommittedEvents() []IDomainEvent {
    return a.uncommittedEvents
}
```

#### **Event Sourced Aggregate (Order)**

File `internal/services/orderservice/internal/orders/models/orders/aggregate/order.go`:

```go
type Order struct {
    *aggregate.EventSourcedAggregateRoot
    shopItems       []*valueobjects.ShopItem
    accountEmail    string
    deliveryAddress string
    deliveryTime    time.Time
    // ... other fields
}

// When - Áp dụng event để thay đổi state
func (o *Order) When(event domain.IDomainEvent) error {
    switch evt := event.(type) {
    case *events.OrderCreatedV1:
        o.shopItems = evt.ShopItems
        o.accountEmail = evt.AccountEmail
        o.deliveryAddress = evt.DeliveryAddress
        // ... set other fields
        return nil
    
    case *events.ShoppingCartUpdatedV1:
        o.shopItems = evt.ShopItems
        return nil
    
    // ... handle other events
    }
}
```

**Cách hoạt động:**
1. Khi tạo Order, ta tạo event `OrderCreatedV1`
2. Event được lưu vào EventStoreDB
3. Để tái tạo Order, ta load tất cả events và gọi `When()` cho mỗi event
4. State của Order được xây dựng lại từ chuỗi events

### 2.4 Event-Driven Architecture

#### **Domain Events**
- Xảy ra **bên trong** một aggregate
- Được lưu cùng với aggregate
- Ví dụ: `OrderCreatedV1`, `ShoppingCartUpdatedV1`

#### **Integration Events**
- Dùng để **giao tiếp giữa các services**
- Được publish lên RabbitMQ
- Ví dụ: `ProductCreatedV1`, `ProductUpdatedV1`, `OrderCreatedV1`

**Luồng Publishing:**

```go
// 1. Tạo integration event
productCreatedEvent := events.NewProductCreatedV1(productDto)

// 2. Publish lên RabbitMQ qua EventBus
err := h.rabbitmqPublisher.PublishMessage(ctx, productCreatedEvent, nil)
```

**Luồng Consuming:**

```go
// Consumer trong CatalogReadService
type ProductCreatedConsumer struct {
    mediator mediatr.Mediator
}

func (c *ProductCreatedConsumer) Handle(ctx context.Context, event *productsService.ProductCreatedV1) error {
    // Chuyển integration event thành internal command
    command := v1.NewCreateProduct(/* ... */)
    
    // Gửi command qua mediator
    _, err := c.mediator.Send(ctx, command)
    return err
}
```

---

## 3. Luồng Dữ Liệu (Data Flow)

### 3.1 Luồng Tạo Sản Phẩm (Create Product)

```
┌──────────┐     ┌─────────────────────┐     ┌──────────────┐
│ Client   │────▶│ CatalogWriteService │────▶│ PostgreSQL   │
└──────────┘     └─────────────────────┘     └──────────────┘
                          │
                          │ publish event
                          ▼
                    ┌──────────┐
                    │ RabbitMQ │
                    └──────────┘
                          │
                          │ consume event
                          ▼
                 ┌────────────────────┐
                 │ CatalogReadService │
                 └────────────────────┘
                          │
                          ▼
                 ┌────────────────────┐
                 │  MongoDB + Redis   │
                 └────────────────────┘
```

#### **Bước 1: Client gửi HTTP Request**

```http
POST /api/v1/products
Content-Type: application/json

{
  "name": "iPhone 15 Pro",
  "description": "Latest iPhone model",
  "price": 1299.99
}
```

#### **Bước 2: HTTP Endpoint nhận request**

File: `catalogwriteservice/internal/products/features/creatingproduct/v1/create_product_endpoint.go`

```go
// @Summary Create new product
// @Tags Products
// @Accept json
// @Produce json
// @Param CreateProductRequest body CreateProductRequest true "Product data"
// @Success 201 {object} CreateProductResponse
// @Router /api/v1/products [post]
func (e *createProductEndpoint) MapRoute() error {
    e.group.POST("", func(c echo.Context) error {
        ctx := c.Request().Context()
        
        // 1. Bind request
        request := &CreateProductRequest{}
        if err := c.Bind(request); err != nil {
            return err
        }
        
        // 2. Tạo command
        command := NewCreateProduct(
            uuid.NewV4(),
            request.Name,
            request.Description,
            request.Price,
            time.Now(),
        )
        
        // 3. Gửi command qua mediator
        result, err := e.mediator.Send(ctx, command)
        if err != nil {
            return err
        }
        
        return c.JSON(http.StatusCreated, result)
    })
}
```

#### **Bước 3: Command Handler xử lý**

File: `catalogwriteservice/internal/products/features/creatingproduct/v1/create_product_handler.go`

```go
type CreateProductHandler struct {
    postgresRepository *data.PostgresProductRepository
    rabbitmqPublisher  messaging.Publisher
    mapper             mapper.Mapper
}

func (h *CreateProductHandler) Handle(ctx context.Context, command *CreateProduct) (*CreateProductResponse, error) {
    // 1. Validate command
    if err := command.Validate(); err != nil {
        return nil, err
    }
    
    // 2. Tạo domain model
    product := &models.Product{
        ProductID:   command.ProductID,
        Name:        command.Name,
        Description: command.Description,
        Price:       command.Price,
        CreatedAt:   command.CreatedAt,
    }
    
    // 3. Lưu vào PostgreSQL
    createdProduct, err := h.postgresRepository.CreateProduct(ctx, product)
    if err != nil {
        return nil, err
    }
    
    // 4. Map sang DTO
    productDto := &dtosV1.ProductDto{}
    h.mapper.Map(createdProduct, productDto)
    
    // 5. Tạo integration event
    productCreatedEvent := events.NewProductCreatedV1(productDto)
    
    // 6. Publish event lên RabbitMQ
    err = h.rabbitmqPublisher.PublishMessage(ctx, productCreatedEvent, nil)
    if err != nil {
        // Log error nhưng không fail request
        log.Error("Failed to publish event", zap.Error(err))
    }
    
    // 7. Return response
    return &CreateProductResponse{Product: productDto}, nil
}
```

#### **Bước 4: CatalogReadService consume event**

File: `catalogreadservice/internal/products/features/creating_product/v1/events/integrationevents/externalevents/product_created_consumer.go`

```go
type ProductCreatedConsumer struct {
    mediator mediatr.Mediator
    mapper   mapper.Mapper
}

func (c *ProductCreatedConsumer) Handle(ctx context.Context, event *productsService.ProductCreatedV1) error {
    // 1. Tạo internal command từ integration event
    command := v1.NewCreateProduct(
        event.ProductDto.ProductID,
        event.ProductDto.Name,
        event.ProductDto.Description,
        event.ProductDto.Price,
    )
    
    // 2. Gửi command qua mediator để lưu vào MongoDB
    _, err := c.mediator.Send(ctx, command)
    return err
}
```

#### **Bước 5: Lưu vào MongoDB và Redis**

File: `catalogreadservice/internal/products/features/creating_product/v1/commands/create_product_handler.go`

```go
func (h *CreateProductHandler) Handle(ctx context.Context, command *CreateProduct) error {
    // 1. Tạo product model
    product := &models.Product{
        ProductID:   command.ProductID,
        Name:        command.Name,
        Description: command.Description,
        Price:       command.Price,
    }
    
    // 2. Lưu vào MongoDB
    err := h.mongoRepository.CreateProduct(ctx, product)
    if err != nil {
        return err
    }
    
    // 3. Cache vào Redis
    productDto := &dtosV1.ProductDto{}
    h.mapper.Map(product, productDto)
    
    cacheKey := fmt.Sprintf("product:%s", product.ProductID)
    h.redisClient.Set(ctx, cacheKey, productDto, 1*time.Hour)
    
    return nil
}
```

### 3.2 Luồng Tạo Đơn Hàng (Create Order) - Event Sourcing

```
┌─────────┐     ┌──────────────┐     ┌──────────────┐
│ Client  │────▶│ OrderService │────▶│ EventStoreDB │
└─────────┘     └──────────────┘     └──────────────┘
                      │                      │
                      │                      │ projection
                      │                      ▼
                      │              ┌────────────────┐
                      │              │    MongoDB     │
                      │              │ + Elasticsearch│
                      │              └────────────────┘
                      │ publish event
                      ▼
                ┌──────────┐
                │ RabbitMQ │
                └──────────┘
```

#### **Bước 1: Client gửi request**

```http
POST /api/v1/orders
Content-Type: application/json

{
  "shopItems": [
    {
      "productId": "123e4567-e89b-12d3-a456-426614174000",
      "quantity": 2,
      "price": 1299.99
    }
  ],
  "accountEmail": "customer@example.com",
  "deliveryAddress": "123 Main St, City",
  "deliveryTime": "2025-11-15T10:00:00Z"
}
```

#### **Bước 2: Create Order Command**

File: `orderservice/internal/orders/features/creating_order/v1/commands/create_order.go`

```go
type CreateOrder struct {
    OrderId         uuid.UUID
    ShopItems       []*dtosV1.ShopItemDto
    AccountEmail    string
    DeliveryAddress string
    DeliveryTime    time.Time
    CreatedAt       time.Time
}

func (c CreateOrder) Validate() error {
    return validation.ValidateStruct(&c,
        validation.Field(&c.ShopItems, validation.Required, validation.Length(1, 100)),
        validation.Field(&c.AccountEmail, validation.Required, is.Email),
        validation.Field(&c.DeliveryAddress, validation.Required),
    )
}
```

#### **Bước 3: Command Handler - Event Sourcing**

File: `orderservice/internal/orders/features/creating_order/v1/commands/create_order_handler.go`

```go
type CreateOrderHandler struct {
    aggregateStore *es.AggregateStore[*aggregate.Order]
    eventPublisher messaging.Publisher
}

func (h *CreateOrderHandler) Handle(ctx context.Context, command *CreateOrder) error {
    // 1. Validate
    if err := command.Validate(); err != nil {
        return err
    }
    
    // 2. Tạo Order aggregate mới
    order := aggregate.NewOrder()
    
    // 3. Map shop items
    shopItems := []*valueobjects.ShopItem{}
    for _, item := range command.ShopItems {
        shopItems = append(shopItems, &valueobjects.ShopItem{
            ProductID: item.ProductID,
            Quantity:  item.Quantity,
            Price:     item.Price,
        })
    }
    
    // 4. Gọi business logic - tạo domain event
    err := order.CreateOrder(
        command.OrderId,
        shopItems,
        command.AccountEmail,
        command.DeliveryAddress,
        command.DeliveryTime,
    )
    if err != nil {
        return err
    }
    
    // 5. Lưu aggregate (và events) vào EventStoreDB
    err = h.aggregateStore.Store(ctx, order)
    if err != nil {
        return err
    }
    
    // 6. Publish integration event
    orderCreatedEvent := events.NewOrderCreatedV1(/* order data */)
    h.eventPublisher.PublishMessage(ctx, orderCreatedEvent, nil)
    
    return nil
}
```

#### **Bước 4: Order Aggregate**

File: `orderservice/internal/orders/models/orders/aggregate/order.go`

```go
func (o *Order) CreateOrder(
    orderId uuid.UUID,
    shopItems []*valueobjects.ShopItem,
    accountEmail string,
    deliveryAddress string,
    deliveryTime time.Time,
) error {
    // Tạo domain event
    orderCreatedEvent := events.NewOrderCreatedV1(
        orderId,
        shopItems,
        accountEmail,
        deliveryAddress,
        deliveryTime,
    )
    
    // Áp dụng event để thay đổi state
    if err := o.Apply(orderCreatedEvent); err != nil {
        return err
    }
    
    return nil
}

// When - Áp dụng event vào aggregate state
func (o *Order) When(event domain.IDomainEvent) error {
    switch evt := event.(type) {
    case *events.OrderCreatedV1:
        o.AggregateID = evt.OrderId.String()
        o.shopItems = evt.ShopItems
        o.accountEmail = evt.AccountEmail
        o.deliveryAddress = evt.DeliveryAddress
        o.deliveryTime = evt.DeliveryTime
        o.status = valueobjects.Pending
        return nil
    }
    return nil
}
```

#### **Bước 5: Projection vào MongoDB/Elasticsearch**

Khi events được lưu vào EventStoreDB, một **Projection Service** sẽ:
1. Subscribe vào EventStoreDB
2. Đọc events mới
3. Project events vào read databases (MongoDB, Elasticsearch)

### 3.3 Luồng Đọc Sản Phẩm (Read Products)

```
┌─────────┐     ┌────────────────────┐     ┌───────┐
│ Client  │────▶│ CatalogReadService │────▶│ Redis │
└─────────┘     └────────────────────┘     └───────┘
                         │                     │
                         │                 Cache miss
                         ▼                     │
                   ┌──────────┐               │
                   │ MongoDB  │◀──────────────┘
                   └──────────┘
```

#### **Query Handler với Cache**

```go
func (h *GetProductByIdHandler) Handle(ctx context.Context, query *GetProductById) (*ProductDto, error) {
    // 1. Check Redis cache
    cacheKey := fmt.Sprintf("product:%s", query.ProductID)
    cachedProduct, err := h.redisClient.Get(ctx, cacheKey)
    
    if err == nil && cachedProduct != nil {
        // Cache hit
        return cachedProduct.(*ProductDto), nil
    }
    
    // 2. Cache miss - query MongoDB
    product, err := h.mongoRepository.GetProductById(ctx, query.ProductID)
    if err != nil {
        return nil, err
    }
    
    // 3. Map to DTO
    productDto := &ProductDto{}
    h.mapper.Map(product, productDto)
    
    // 4. Cache result
    h.redisClient.Set(ctx, cacheKey, productDto, 1*time.Hour)
    
    return productDto, nil
}
```

---

## 4. Hướng Dẫn Thêm Tính Năng Mới

### 4.1 Checklist Thêm Feature

- [ ] 1. Xác định feature thuộc service nào
- [ ] 2. Xác định là Command (write) hay Query (read)
- [ ] 3. Tạo thư mục feature mới
- [ ] 4. Tạo Command/Query struct
- [ ] 5. Tạo Handler
- [ ] 6. Tạo HTTP Endpoint
- [ ] 7. Tạo DTOs
- [ ] 8. Tạo Integration Events (nếu cần)
- [ ] 9. Đăng ký với DI Container (FX)
- [ ] 10. Viết tests
- [ ] 11. Cập nhật Swagger docs
- [ ] 12. Kiểm tra observability (logs, traces, metrics)

### 4.2 Ví Dụ: Thêm Feature "Update Product Price"

#### **Bước 1: Tạo cấu trúc thư mục**

```bash
cd internal/services/catalogwriteservice/internal/products/features
mkdir -p updatingproductprice/v1/{dtos,events}
```

Cấu trúc:
```
updatingproductprice/
└── v1/
    ├── update_product_price.go          # Command
    ├── update_product_price_handler.go  # Handler
    ├── update_product_price_endpoint.go # HTTP endpoint
    ├── dtos/
    │   └── update_product_price_dto.go
    └── events/
        └── product_price_updated.go     # Integration event
```

#### **Bước 2: Tạo Command**

File: `update_product_price.go`

```go
package v1

import (
    "time"
    
    validation "github.com/go-ozzo/ozzo-validation"
    "github.com/gofrs/uuid"
)

type UpdateProductPrice struct {
    ProductID uuid.UUID `json:"productId"`
    NewPrice  float64   `json:"newPrice"`
    UpdatedAt time.Time `json:"updatedAt"`
}

func NewUpdateProductPrice(productID uuid.UUID, newPrice float64) *UpdateProductPrice {
    return &UpdateProductPrice{
        ProductID: productID,
        NewPrice:  newPrice,
        UpdatedAt: time.Now(),
    }
}

func (c *UpdateProductPrice) Validate() error {
    return validation.ValidateStruct(c,
        validation.Field(&c.ProductID, validation.Required),
        validation.Field(&c.NewPrice, validation.Required, validation.Min(0.0)),
    )
}
```

#### **Bước 3: Tạo Handler**

File: `update_product_price_handler.go`

```go
package v1

import (
    "context"
    "fmt"
    
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/pkg/core/messaging"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/pkg/mapper"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/services/catalogwriteservice/internal/products/data"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/services/catalogwriteservice/internal/products/features/updatingproductprice/v1/events"
    "go.uber.org/zap"
)

type UpdateProductPriceHandler struct {
    log                *zap.Logger
    postgresRepository *data.PostgresProductRepository
    rabbitmqPublisher  messaging.Publisher
    mapper             mapper.Mapper
}

func NewUpdateProductPriceHandler(
    log *zap.Logger,
    postgresRepository *data.PostgresProductRepository,
    rabbitmqPublisher messaging.Publisher,
    mapper mapper.Mapper,
) *UpdateProductPriceHandler {
    return &UpdateProductPriceHandler{
        log:                log,
        postgresRepository: postgresRepository,
        rabbitmqPublisher:  rabbitmqPublisher,
        mapper:             mapper,
    }
}

func (h *UpdateProductPriceHandler) Handle(ctx context.Context, command *UpdateProductPrice) error {
    // 1. Validate command
    if err := command.Validate(); err != nil {
        return fmt.Errorf("invalid command: %w", err)
    }
    
    // 2. Get product from database
    product, err := h.postgresRepository.GetProductByID(ctx, command.ProductID)
    if err != nil {
        return fmt.Errorf("failed to get product: %w", err)
    }
    
    // 3. Update price
    oldPrice := product.Price
    product.Price = command.NewPrice
    product.UpdatedAt = command.UpdatedAt
    
    // 4. Save to database
    if err := h.postgresRepository.UpdateProduct(ctx, product); err != nil {
        return fmt.Errorf("failed to update product: %w", err)
    }
    
    h.log.Info("Product price updated",
        zap.String("productId", product.ProductID.String()),
        zap.Float64("oldPrice", oldPrice),
        zap.Float64("newPrice", command.NewPrice),
    )
    
    // 5. Create and publish integration event
    productDto := &dtos.ProductDto{}
    h.mapper.Map(product, productDto)
    
    event := events.NewProductPriceUpdatedV1(productDto, oldPrice, command.NewPrice)
    
    if err := h.rabbitmqPublisher.PublishMessage(ctx, event, nil); err != nil {
        h.log.Error("Failed to publish integration event", zap.Error(err))
        // Don't fail the request
    }
    
    return nil
}
```

#### **Bước 4: Tạo Integration Event**

File: `events/product_price_updated.go`

```go
package events

import (
    "time"
    
    "github.com/gofrs/uuid"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/pkg/core/messaging/types"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/services/catalogwriteservice/internal/products/dtos/v1"
)

type ProductPriceUpdatedV1 struct {
    *types.Message
    Product  *dtos.ProductDto `json:"product"`
    OldPrice float64          `json:"oldPrice"`
    NewPrice float64          `json:"newPrice"`
}

func NewProductPriceUpdatedV1(product *dtos.ProductDto, oldPrice, newPrice float64) *ProductPriceUpdatedV1 {
    return &ProductPriceUpdatedV1{
        Message:  types.NewMessage(uuid.Must(uuid.NewV4()).String()),
        Product:  product,
        OldPrice: oldPrice,
        NewPrice: newPrice,
    }
}

func (e *ProductPriceUpdatedV1) GetEventName() string {
    return "ProductPriceUpdatedV1"
}
```

#### **Bước 5: Tạo HTTP Endpoint**

File: `update_product_price_endpoint.go`

```go
package v1

import (
    "net/http"
    
    "github.com/labstack/echo/v4"
    "github.com/mehdihadeli/go-mediatr"
    "github.com/gofrs/uuid"
)

type updateProductPriceEndpoint struct {
    mediator mediatr.Mediator
    group    *echo.Group
}

func NewUpdateProductPriceEndpoint(mediator mediatr.Mediator, group *echo.Group) *updateProductPriceEndpoint {
    return &updateProductPriceEndpoint{
        mediator: mediator,
        group:    group,
    }
}

type UpdateProductPriceRequest struct {
    NewPrice float64 `json:"newPrice" validate:"required,min=0"`
}

// @Summary Update product price
// @Description Update the price of a specific product
// @Tags Products
// @Accept json
// @Produce json
// @Param id path string true "Product ID"
// @Param request body UpdateProductPriceRequest true "New price"
// @Success 200 {object} map[string]string
// @Failure 400 {object} map[string]string
// @Failure 404 {object} map[string]string
// @Router /api/v1/products/{id}/price [put]
func (e *updateProductPriceEndpoint) MapRoute() {
    e.group.PUT("/:id/price", func(c echo.Context) error {
        ctx := c.Request().Context()
        
        // Parse product ID
        productID, err := uuid.FromString(c.Param("id"))
        if err != nil {
            return c.JSON(http.StatusBadRequest, map[string]string{
                "error": "Invalid product ID",
            })
        }
        
        // Bind request
        request := &UpdateProductPriceRequest{}
        if err := c.Bind(request); err != nil {
            return c.JSON(http.StatusBadRequest, map[string]string{
                "error": "Invalid request body",
            })
        }
        
        // Validate request
        if err := c.Validate(request); err != nil {
            return c.JSON(http.StatusBadRequest, map[string]string{
                "error": err.Error(),
            })
        }
        
        // Create command
        command := NewUpdateProductPrice(productID, request.NewPrice)
        
        // Send via mediator
        _, err = e.mediator.Send(ctx, command)
        if err != nil {
            return c.JSON(http.StatusInternalServerError, map[string]string{
                "error": err.Error(),
            })
        }
        
        return c.JSON(http.StatusOK, map[string]string{
            "message": "Product price updated successfully",
        })
    })
}
```

#### **Bước 6: Đăng ký với FX**

File: `catalogwriteservice/internal/products/products_fx.go`

```go
import (
    updateproductpricev1 "path/to/updatingproductprice/v1"
)

var Module = fx.Module("products",
    // ... existing registrations
    
    // Register handler
    fx.Provide(
        updateproductpricev1.NewUpdateProductPriceHandler,
        fx.Annotate(
            func(h *updateproductpricev1.UpdateProductPriceHandler) mediatr.RequestHandler[*updateproductpricev1.UpdateProductPrice, *mediatr.Unit] {
                return h
            },
            fx.As(new(mediatr.RequestHandler[*updateproductpricev1.UpdateProductPrice, *mediatr.Unit])),
        ),
    ),
    
    // Register endpoint
    fx.Provide(updateproductpricev1.NewUpdateProductPriceEndpoint),
    
    fx.Invoke(func(endpoint *updateproductpricev1.updateProductPriceEndpoint) {
        endpoint.MapRoute()
    }),
)
```

#### **Bước 7: Viết Unit Test**

File: `update_product_price_handler_test.go`

```go
package v1_test

import (
    "context"
    "testing"
    
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "github.com/gofrs/uuid"
    
    v1 "path/to/updatingproductprice/v1"
)

func TestUpdateProductPriceHandler_Handle(t *testing.T) {
    // Setup
    mockRepo := new(MockProductRepository)
    mockPublisher := new(MockPublisher)
    mockMapper := new(MockMapper)
    mockLogger := zap.NewNop()
    
    handler := v1.NewUpdateProductPriceHandler(
        mockLogger,
        mockRepo,
        mockPublisher,
        mockMapper,
    )
    
    productID := uuid.Must(uuid.NewV4())
    command := v1.NewUpdateProductPrice(productID, 999.99)
    
    // Mock expectations
    existingProduct := &models.Product{
        ProductID: productID,
        Price:     799.99,
    }
    mockRepo.On("GetProductByID", mock.Anything, productID).Return(existingProduct, nil)
    mockRepo.On("UpdateProduct", mock.Anything, mock.Anything).Return(nil)
    mockPublisher.On("PublishMessage", mock.Anything, mock.Anything, mock.Anything).Return(nil)
    mockMapper.On("Map", mock.Anything, mock.Anything).Return(nil)
    
    // Execute
    err := handler.Handle(context.Background(), command)
    
    // Assert
    assert.NoError(t, err)
    mockRepo.AssertExpectations(t)
    mockPublisher.AssertExpectations(t)
}
```

#### **Bước 8: Cập nhật Swagger**

```bash
# Chạy swag init để generate docs
make swagger
```

Hoặc:

```bash
cd internal/services/catalogwriteservice
swag init -g cmd/main.go -o docs
```

#### **Bước 9: Test thủ công**

```bash
# Start service
make run-catalogwriteservice

# Test endpoint
curl -X PUT http://localhost:5001/api/v1/products/123e4567-e89b-12d3-a456-426614174000/price \
  -H "Content-Type: application/json" \
  -d '{"newPrice": 999.99}'
```

### 4.3 Thêm Feature với Event Sourcing (OrderService)

Khi thêm feature vào **OrderService**, cần thêm bước xử lý **domain events**.

**Ví dụ: Feature "Cancel Order"**

#### **Bước 1: Tạo Domain Event**

File: `orderservice/internal/orders/models/orders/events/order_cancelled.go`

```go
package events

import (
    "time"
    
    "github.com/gofrs/uuid"
    "github.com/mehdihadeli/go-ecommerce-microservices/internal/pkg/core/domain"
)

type OrderCancelledV1 struct {
    *domain.DomainEvent
    OrderID       uuid.UUID `json:"orderId"`
    Reason        string    `json:"reason"`
    CancelledAt   time.Time `json:"cancelledAt"`
}

func NewOrderCancelledV1(orderID uuid.UUID, reason string) *OrderCancelledV1 {
    return &OrderCancelledV1{
        DomainEvent: domain.NewDomainEvent(uuid.Must(uuid.NewV4()).String()),
        OrderID:     orderID,
        Reason:      reason,
        CancelledAt: time.Now(),
    }
}
```

#### **Bước 2: Cập nhật Order Aggregate**

File: `orderservice/internal/orders/models/orders/aggregate/order.go`

```go
// Business logic method
func (o *Order) CancelOrder(reason string) error {
    // Business rule validation
    if o.status == valueobjects.Completed {
        return errors.New("cannot cancel completed order")
    }
    
    if o.status == valueobjects.Cancelled {
        return errors.New("order already cancelled")
    }
    
    // Create domain event
    event := events.NewOrderCancelledV1(o.GetID(), reason)
    
    // Apply event
    return o.Apply(event)
}

// Event application method
func (o *Order) When(event domain.IDomainEvent) error {
    switch evt := event.(type) {
    case *events.OrderCreatedV1:
        // ... existing code
        
    case *events.OrderCancelledV1:
        o.status = valueobjects.Cancelled
        o.cancelledAt = evt.CancelledAt
        o.cancellationReason = evt.Reason
        return nil
    }
    
    return nil
}
```

#### **Bước 3: Tạo Command Handler**

```go
func (h *CancelOrderHandler) Handle(ctx context.Context, command *CancelOrder) error {
    // 1. Load aggregate from event store
    order, err := h.aggregateStore.Load(ctx, command.OrderID.String())
    if err != nil {
        return err
    }
    
    // 2. Execute business logic
    if err := order.CancelOrder(command.Reason); err != nil {
        return err
    }
    
    // 3. Save aggregate (persists new events)
    if err := h.aggregateStore.Store(ctx, order); err != nil {
        return err
    }
    
    // 4. Publish integration event
    event := integrationevents.NewOrderCancelledV1(/* ... */)
    h.publisher.PublishMessage(ctx, event, nil)
    
    return nil
}
```

---

## 5. Hướng Dẫn Chỉnh Sửa/Bảo Trì

### 5.1 Sửa Lỗi trong Existing Feature

#### **Scenario: Sửa validation logic trong CreateProduct**

**Bước 1: Xác định file cần sửa**

```bash
# Tìm file validation
find internal/services/catalogwriteservice -name "*create_product.go"
```

**Bước 2: Đọc code hiện tại**

File: `catalogwriteservice/internal/products/features/creatingproduct/v1/create_product.go`

**Bước 3: Sửa validation**

```go
func (c *CreateProduct) Validate() error {
    return validation.ValidateStruct(c,
        validation.Field(&c.Name, 
            validation.Required,
            validation.Length(3, 100),  // Thêm length constraint
        ),
        validation.Field(&c.Description, 
            validation.Required,
            validation.Length(10, 500), // Thêm length constraint
        ),
        validation.Field(&c.Price, 
            validation.Required,
            validation.Min(0.01),       // Giá phải > 0
            validation.Max(999999.99),  // Giá tối đa
        ),
    )
}
```

**Bước 4: Update unit test**

```go
func TestCreateProduct_Validate(t *testing.T) {
    tests := []struct {
        name    string
        command *CreateProduct
        wantErr bool
    }{
        {
            name: "valid product",
            command: &CreateProduct{
                Name:        "Valid Product",
                Description: "This is a valid description",
                Price:       99.99,
            },
            wantErr: false,
        },
        {
            name: "name too short",
            command: &CreateProduct{
                Name:        "AB",  // Too short
                Description: "Valid description here",
                Price:       99.99,
            },
            wantErr: true,
        },
        {
            name: "price is zero",
            command: &CreateProduct{
                Name:        "Valid Product",
                Description: "Valid description",
                Price:       0,  // Invalid
            },
            wantErr: true,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := tt.command.Validate()
            if tt.wantErr {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

**Bước 5: Run tests**

```bash
cd internal/services/catalogwriteservice
go test ./internal/products/features/creatingproduct/v1/... -v
```

### 5.2 Cập Nhật Database Schema

#### **Scenario: Thêm trường mới vào Product table**

**Bước 1: Tạo migration file**

```bash
# Sử dụng go-migrate
migrate create -ext sql -dir internal/services/catalogwriteservice/migrations -seq add_product_sku
```

**Bước 2: Viết migration**

File: `migrations/000002_add_product_sku.up.sql`

```sql
-- Add SKU column
ALTER TABLE products ADD COLUMN sku VARCHAR(50) UNIQUE;

-- Add index
CREATE INDEX idx_products_sku ON products(sku);

-- Add comment
COMMENT ON COLUMN products.sku IS 'Stock Keeping Unit - unique product identifier';
```

File: `migrations/000002_add_product_sku.down.sql`

```sql
-- Rollback migration
DROP INDEX IF EXISTS idx_products_sku;
ALTER TABLE products DROP COLUMN IF EXISTS sku;
```

**Bước 3: Cập nhật model**

File: `catalogwriteservice/internal/products/models/product.go`

```go
type Product struct {
    ProductID   uuid.UUID `gorm:"primaryKey;type:uuid"`
    Name        string    `gorm:"size:100;not null"`
    Description string    `gorm:"size:500"`
    Price       float64   `gorm:"not null"`
    SKU         string    `gorm:"size:50;unique"` // ← NEW
    CreatedAt   time.Time
    UpdatedAt   time.Time
}
```

**Bước 4: Cập nhật DTO**

```go
type ProductDto struct {
    ProductID   string  `json:"productId"`
    Name        string  `json:"name"`
    Description string  `json:"description"`
    Price       float64 `json:"price"`
    SKU         string  `json:"sku"` // ← NEW
}
```

**Bước 5: Cập nhật Commands/Queries**

```go
type CreateProduct struct {
    ProductID   uuid.UUID
    Name        string
    Description string
    Price       float64
    SKU         string    // ← NEW
    CreatedAt   time.Time
}
```

**Bước 6: Run migration**

```bash
make migrate-up-catalogwriteservice
```

Hoặc:

```bash
migrate -path internal/services/catalogwriteservice/migrations \
        -database "postgresql://user:pass@localhost:5432/catalogwritedb?sslmode=disable" \
        up
```

**Bước 7: Test**

```bash
# Run integration tests
make test-integration-catalogwriteservice
```

### 5.3 Thay Đổi Message Broker Configuration

#### **Scenario: Thêm Dead Letter Queue cho RabbitMQ**

**Bước 1: Cập nhật config**

File: `internal/services/catalogwriteservice/config/config.go`

```go
type RabbitMQConfig struct {
    Host            string
    Port            int
    User            string
    Password        string
    Exchange        string
    EnableDLQ       bool   // ← NEW
    DLQExchange     string // ← NEW
    DLQRetryLimit   int    // ← NEW
}
```

**Bước 2: Cập nhật config file**

File: `internal/services/catalogwriteservice/config/config.yaml`

```yaml
rabbitmq:
  host: localhost
  port: 5672
  user: guest
  password: guest
  exchange: catalog-exchange
  enableDLQ: true              # ← NEW
  dlqExchange: catalog-dlq     # ← NEW
  dlqRetryLimit: 3             # ← NEW
```

**Bước 3: Cập nhật RabbitMQ initialization**

File: `internal/pkg/rabbitmq/rabbitmq_fx.go`

```go
func setupRabbitMQ(config *RabbitMQConfig) (*rabbitmq.Connection, error) {
    conn := rabbitmq.NewConnection(/* ... */)
    
    // Declare main exchange
    if err := conn.DeclareExchange(config.Exchange); err != nil {
        return nil, err
    }
    
    // Setup DLQ if enabled
    if config.EnableDLQ {
        // Declare DLQ exchange
        if err := conn.DeclareExchange(config.DLQExchange); err != nil {
            return nil, err
        }
        
        // Declare DLQ queue
        dlqQueue := config.DLQExchange + "-queue"
        if err := conn.DeclareQueue(dlqQueue, map[string]interface{}{
            "x-queue-type": "quorum",
        }); err != nil {
            return nil, err
        }
        
        // Bind DLQ
        if err := conn.BindQueue(dlqQueue, config.DLQExchange, "#"); err != nil {
            return nil, err
        }
    }
    
    return conn, nil
}
```

**Bước 4: Cập nhật Consumer với retry logic**

```go
func (c *Consumer) Handle(ctx context.Context, msg *amqp.Delivery) error {
    retryCount := getRetryCount(msg)
    
    err := c.processMessage(ctx, msg)
    if err != nil {
        if retryCount < c.config.DLQRetryLimit {
            // Retry with backoff
            return c.requeue(msg, retryCount+1)
        } else {
            // Send to DLQ
            return c.sendToDLQ(msg, err)
        }
    }
    
    return nil
}
```

### 5.4 Performance Optimization

#### **Scenario: Tối ưu query performance với indexing**

**Bước 1: Phân tích slow queries**

```bash
# Enable PostgreSQL slow query log
# In postgresql.conf:
# log_min_duration_statement = 100  # Log queries > 100ms
```

**Bước 2: Xem execution plan**

```sql
EXPLAIN ANALYZE
SELECT * FROM products
WHERE name ILIKE '%phone%'
AND price BETWEEN 500 AND 1500;
```

**Bước 3: Tạo migration để thêm indexes**

```sql
-- Add GIN index for full-text search
CREATE INDEX idx_products_name_gin ON products USING gin(to_tsvector('english', name));

-- Add B-tree index for price range queries
CREATE INDEX idx_products_price ON products(price);

-- Composite index for common query pattern
CREATE INDEX idx_products_name_price ON products(name, price);
```

**Bước 4: Cập nhật repository với optimized query**

```go
func (r *PostgresProductRepository) SearchProducts(ctx context.Context, query string, minPrice, maxPrice float64) ([]*models.Product, error) {
    var products []*models.Product
    
    // Use full-text search with index
    err := r.db.WithContext(ctx).
        Where("to_tsvector('english', name) @@ plainto_tsquery('english', ?)", query).
        Where("price BETWEEN ? AND ?", minPrice, maxPrice).
        Find(&products).Error
    
    return products, err
}
```

**Bước 5: Benchmark**

```go
func BenchmarkSearchProducts(b *testing.B) {
    repo := setupTestRepository()
    ctx := context.Background()
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, _ = repo.SearchProducts(ctx, "phone", 500, 1500)
    }
}
```

---

## 6. Best Practices

### 6.1 Code Organization

✅ **DO:**
- Tổ chức code theo **Vertical Slice Architecture** (theo feature)
- Mỗi feature có cấu trúc đầy đủ: command/query, handler, endpoint, DTOs, events
- Đặt tên folder theo format: `{verb}{noun}` (ví dụ: `creatingproduct`, `updatingorder`)
- Version API endpoints (`/api/v1/products`)

❌ **DON'T:**
- Đừng tổ chức code theo layer truyền thống (controllers/, services/, repositories/)
- Đừng để các features phụ thuộc lẫn nhau
- Đừng share models giữa các features (dùng DTOs)

### 6.2 CQRS Implementation

✅ **DO:**
- Commands: Validate input, thực hiện business logic, publish events
- Queries: Chỉ đọc dữ liệu, không thay đổi state
- Dùng DTOs khác nhau cho input và output
- Cache queries khi có thể (Redis)

❌ **DON'T:**
- Đừng thực hiện business logic trong Query handlers
- Đừng return domain models trực tiếp từ APIs (dùng DTOs)
- Đừng gọi Command từ Query hoặc ngược lại

### 6.3 Event-Driven Architecture

✅ **DO:**
- **Domain Events**: Nội bộ aggregate, mô tả điều gì đã xảy ra
- **Integration Events**: Giao tiếp giữa services, mang dữ liệu cần thiết
- Làm cho events **immutable**
- Include metadata: `eventId`, `timestamp`, `version`
- Handle event processing failures với retry và DLQ

❌ **DON'T:**
- Đừng chứa quá nhiều data trong event (chỉ cần thiết)
- Đừng làm events có side effects
- Đừng phụ thuộc vào thứ tự events (trừ khi dùng Event Sourcing)

### 6.4 Error Handling

✅ **DO:**

```go
func (h *Handler) Handle(ctx context.Context, cmd *Command) error {
    // 1. Validation errors - 400 Bad Request
    if err := cmd.Validate(); err != nil {
        return httperrors.NewBadRequestError(err.Error())
    }
    
    // 2. Not found - 404
    product, err := h.repo.GetProduct(ctx, cmd.ProductID)
    if err != nil {
        if errors.Is(err, gorm.ErrRecordNotFound) {
            return httperrors.NewNotFoundError("product not found")
        }
        return err
    }
    
    // 3. Business rule violation - 422 Unprocessable Entity
    if product.Price < 0 {
        return httperrors.NewUnprocessableEntityError("price cannot be negative")
    }
    
    // 4. Unexpected errors - 500 Internal Server Error
    if err := h.repo.Save(ctx, product); err != nil {
        h.log.Error("Failed to save product", zap.Error(err))
        return httperrors.NewInternalServerError("failed to save product")
    }
    
    return nil
}
```

❌ **DON'T:**
- Đừng expose internal errors cho client
- Đừng ignore errors
- Đừng dùng panic cho expected errors

### 6.5 Logging và Observability

✅ **DO:**

```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.uber.org/zap"
)

func (h *Handler) Handle(ctx context.Context, cmd *Command) error {
    // 1. Start tracing span
    tracer := otel.Tracer("catalogwriteservice")
    ctx, span := tracer.Start(ctx, "CreateProduct")
    defer span.End()
    
    span.SetAttributes(
        attribute.String("product.id", cmd.ProductID.String()),
        attribute.String("product.name", cmd.Name),
    )
    
    // 2. Structured logging
    h.log.Info("Creating product",
        zap.String("productId", cmd.ProductID.String()),
        zap.String("name", cmd.Name),
        zap.Float64("price", cmd.Price),
    )
    
    // 3. Log errors with context
    if err := h.repo.Save(ctx, product); err != nil {
        span.RecordError(err)
        h.log.Error("Failed to save product",
            zap.Error(err),
            zap.String("productId", cmd.ProductID.String()),
        )
        return err
    }
    
    // 4. Log important events
    h.log.Info("Product created successfully",
        zap.String("productId", product.ProductID.String()),
        zap.Duration("duration", time.Since(startTime)),
    )
    
    return nil
}
```

❌ **DON'T:**
- Đừng log sensitive data (passwords, tokens, credit cards)
- Đừng dùng `fmt.Println()` trong production code
- Đừng log quá nhiều (performance impact)

### 6.6 Testing Strategy

✅ **DO:**

```go
// Unit Test - Test business logic
func TestCreateProductHandler_Handle_Success(t *testing.T) {
    // Arrange
    mockRepo := new(MockRepository)
    mockPublisher := new(MockPublisher)
    handler := NewCreateProductHandler(mockRepo, mockPublisher)
    
    command := &CreateProduct{
        ProductID: uuid.NewV4(),
        Name:      "Test Product",
        Price:     99.99,
    }
    
    mockRepo.On("Save", mock.Anything, mock.Anything).Return(nil)
    mockPublisher.On("Publish", mock.Anything, mock.Anything).Return(nil)
    
    // Act
    err := handler.Handle(context.Background(), command)
    
    // Assert
    assert.NoError(t, err)
    mockRepo.AssertExpectations(t)
    mockPublisher.AssertExpectations(t)
}

// Integration Test - Test with real database
func TestCreateProduct_Integration(t *testing.T) {
    // Setup test database
    db := setupTestDB(t)
    defer cleanupTestDB(t, db)
    
    repo := NewPostgresProductRepository(db)
    handler := NewCreateProductHandler(repo, nil)
    
    command := &CreateProduct{
        ProductID: uuid.NewV4(),
        Name:      "Integration Test Product",
        Price:     99.99,
    }
    
    // Execute
    err := handler.Handle(context.Background(), command)
    assert.NoError(t, err)
    
    // Verify
    saved, err := repo.GetProduct(context.Background(), command.ProductID)
    assert.NoError(t, err)
    assert.Equal(t, command.Name, saved.Name)
}

// E2E Test - Test entire flow
func TestCreateProductEndpoint_E2E(t *testing.T) {
    // Start test server
    server := startTestServer(t)
    defer server.Close()
    
    // Send HTTP request
    response := sendRequest(t, "POST", "/api/v1/products", map[string]interface{}{
        "name":  "E2E Test Product",
        "price": 99.99,
    })
    
    assert.Equal(t, http.StatusCreated, response.StatusCode)
    
    // Verify in database
    // ...
}
```

### 6.7 Security

✅ **DO:**
- Validate ALL inputs (commands, queries, DTOs)
- Sanitize user input để tránh SQL Injection, XSS
- Dùng prepared statements
- Implement rate limiting
- Log security events (failed authentication, suspicious activity)
- Encrypt sensitive data at rest và in transit

❌ **DON'T:**
- Đừng trust user input
- Đừng hardcode credentials trong code
- Đừng expose internal errors trong API responses

### 6.8 Configuration Management

✅ **DO:**

```go
// Use environment-specific configs
type Config struct {
    Environment string          `mapstructure:"environment"` // dev, staging, prod
    Server      ServerConfig    `mapstructure:"server"`
    Database    DatabaseConfig  `mapstructure:"database"`
    RabbitMQ    RabbitMQConfig  `mapstructure:"rabbitmq"`
}

func LoadConfig(env string) (*Config, error) {
    viper.SetConfigName(fmt.Sprintf("config.%s", env))
    viper.SetConfigType("yaml")
    viper.AddConfigPath("./config")
    
    // Override with environment variables
    viper.AutomaticEnv()
    viper.SetEnvPrefix("APP")
    
    if err := viper.ReadInConfig(); err != nil {
        return nil, err
    }
    
    var config Config
    if err := viper.Unmarshal(&config); err != nil {
        return nil, err
    }
    
    return &config, nil
}
```

❌ **DON'T:**
- Đừng commit secrets vào git
- Đừng dùng config production cho development

---

## 7. Testing Guidelines

### 7.1 Test Structure

```
internal/services/{service}/
└── internal/
    └── {domain}/
        └── features/
            └── {feature}/
                └── v1/
                    ├── {feature}.go
                    ├── {feature}_handler.go
                    ├── {feature}_handler_test.go      # Unit tests
                    ├── {feature}_integration_test.go  # Integration tests
                    └── {feature}_e2e_test.go          # E2E tests
```

### 7.2 Running Tests

```bash
# Unit tests
make test-unit

# Specific service
cd internal/services/catalogwriteservice
go test ./... -v

# With coverage
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out

# Integration tests (requires Docker)
make test-integration

# E2E tests
make test-e2e

# All tests
make test
```

### 7.3 Test Fixtures

**Setup test database:**

```go
func setupTestDB(t *testing.T) *gorm.DB {
    dsn := "host=localhost user=test password=test dbname=test_db port=5433 sslmode=disable"
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    require.NoError(t, err)
    
    // Run migrations
    err = db.AutoMigrate(&models.Product{})
    require.NoError(t, err)
    
    return db
}

func cleanupTestDB(t *testing.T, db *gorm.DB) {
    db.Exec("TRUNCATE TABLE products CASCADE")
}
```

**Test with testcontainers:**

```go
import "github.com/testcontainers/testcontainers-go"

func setupPostgresContainer(t *testing.T) (*postgres.PostgresContainer, *gorm.DB) {
    ctx := context.Background()
    
    pgContainer, err := postgres.RunContainer(ctx,
        testcontainers.WithImage("postgres:15-alpine"),
        postgres.WithDatabase("test_db"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
    )
    require.NoError(t, err)
    
    connStr, err := pgContainer.ConnectionString(ctx)
    require.NoError(t, err)
    
    db, err := gorm.Open(postgres.Open(connStr), &gorm.Config{})
    require.NoError(t, err)
    
    return pgContainer, db
}
```

### 7.4 Mocking

**Using mockery:**

```bash
# Generate mocks
mockery --name=ProductRepository --dir=./internal/products/data --output=./internal/products/data/mocks
```

**Using mocks:**

```go
func TestHandler_WithMock(t *testing.T) {
    mockRepo := new(mocks.ProductRepository)
    
    // Setup expectations
    expectedProduct := &models.Product{
        ProductID: uuid.NewV4(),
        Name:      "Test",
    }
    mockRepo.On("GetProduct", mock.Anything, mock.Anything).
        Return(expectedProduct, nil)
    
    // Use mock
    handler := NewHandler(mockRepo)
    result, err := handler.Handle(ctx, command)
    
    // Verify
    assert.NoError(t, err)
    mockRepo.AssertExpectations(t)
}
```

---

## 8. Troubleshooting

### 8.1 Common Issues

#### **Issue: Service không start được**

**Triệu chứng:**
```
Error: failed to connect to database: connection refused
```

**Giải pháp:**

1. Kiểm tra Docker containers:
```bash
docker-compose ps
docker-compose logs postgres
```

2. Kiểm tra config:
```yaml
# config/config.yaml
database:
  host: localhost    # Đổi thành 'postgres' nếu chạy trong Docker
  port: 5432
```

3. Kiểm tra network:
```bash
docker network ls
docker network inspect {network-name}
```

#### **Issue: RabbitMQ connection failed**

**Triệu chứng:**
```
Error: failed to connect to RabbitMQ: dial tcp: connection refused
```

**Giải pháp:**

1. Verify RabbitMQ is running:
```bash
docker-compose ps rabbitmq
docker-compose logs rabbitmq
```

2. Check RabbitMQ Management UI:
```
http://localhost:15672
Username: guest
Password: guest
```

3. Verify exchanges and queues:
```bash
# List exchanges
docker exec rabbitmq rabbitmqctl list_exchanges

# List queues
docker exec rabbitmq rabbitmqctl list_queues
```

#### **Issue: Migration failed**

**Triệu chứng:**
```
Error: Dirty database version 3. Fix and force version.
```

**Giải pháp:**

1. Check migration status:
```bash
migrate -path ./migrations -database "postgresql://..." version
```

2. Force version (be careful!):
```bash
migrate -path ./migrations -database "postgresql://..." force 2
```

3. Rollback and retry:
```bash
migrate -path ./migrations -database "postgresql://..." down 1
migrate -path ./migrations -database "postgresql://..." up
```

### 8.2 Debugging

#### **Enable Debug Logging:**

```yaml
# config/config.yaml
logger:
  level: debug    # trace, debug, info, warn, error
  development: true
```

#### **Tracing với Jaeger:**

1. Access Jaeger UI:
```
http://localhost:16686
```

2. Search traces:
- Service: `catalogwriteservice`
- Operation: `CreateProduct`
- Tags: `error=true`

#### **Monitor với Prometheus:**

1. Access Prometheus:
```
http://localhost:9090
```

2. Useful queries:
```promql
# Request rate
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m])

# P95 latency
histogram_quantile(0.95, http_request_duration_seconds_bucket)
```

### 8.3 Performance Issues

#### **Slow Queries:**

```sql
-- PostgreSQL: Enable slow query log
ALTER DATABASE catalogwritedb SET log_min_duration_statement = 100;

-- View slow queries
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

#### **Memory Leaks:**

```bash
# Profile memory usage
go test -memprofile=mem.prof ./...
go tool pprof mem.prof

# Commands in pprof:
# (pprof) top10
# (pprof) list {function_name}
# (pprof) web
```

#### **High CPU Usage:**

```bash
# CPU profiling
go test -cpuprofile=cpu.prof ./...
go tool pprof cpu.prof
```

### 8.4 Event Sourcing Issues

#### **Issue: Aggregate load slow**

**Giải pháp:**
- Implement snapshots
- Reduce event size
- Add projection for queries

#### **Issue: Event version conflict**

```go
// Implement optimistic concurrency
func (s *AggregateStore) Store(ctx context.Context, aggregate *Aggregate) error {
    expectedVersion := aggregate.GetVersion()
    
    events := aggregate.GetUncommittedEvents()
    
    // Store with expected version
    err := s.eventStore.AppendToStream(ctx, 
        aggregate.GetID(),
        expectedVersion,  // This will fail if version mismatch
        events,
    )
    
    if err != nil {
        if errors.Is(err, ErrWrongExpectedVersion) {
            return ErrConcurrencyConflict
        }
        return err
    }
    
    return nil
}
```

---

## 9. Deployment

### 9.1 Docker Build

```bash
# Build single service
docker build -t catalogwriteservice:latest \
  -f internal/services/catalogwriteservice/Dockerfile .

# Build all services
make build-docker
```

### 9.2 Docker Compose

```yaml
version: '3.8'

services:
  catalogwriteservice:
    image: catalogwriteservice:latest
    environment:
      - ENVIRONMENT=production
      - DATABASE_HOST=postgres
      - RABBITMQ_HOST=rabbitmq
    depends_on:
      - postgres
      - rabbitmq
    ports:
      - "5001:5001"
      - "6001:6001"
```

### 9.3 Kubernetes (Example)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogwriteservice
spec:
  replicas: 3
  selector:
    matchLabels:
      app: catalogwriteservice
  template:
    metadata:
      labels:
        app: catalogwriteservice
    spec:
      containers:
      - name: catalogwriteservice
        image: catalogwriteservice:latest
        ports:
        - containerPort: 5001
        - containerPort: 6001
        env:
        - name: ENVIRONMENT
          value: "production"
        - name: DATABASE_HOST
          valueFrom:
            configMapKeyRef:
              name: catalogwrite-config
              key: database.host
        livenessProbe:
          httpGet:
            path: /health/live
            port: 5001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 5001
          initialDelaySeconds: 10
          periodSeconds: 5
```

---

## 10. Tài Liệu Tham Khảo

### 10.1 Kiến Trúc
- [Vertical Slice Architecture](https://jimmybogard.com/vertical-slice-architecture/)
- [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Domain-Driven Design](https://domainlanguage.com/ddd/)

### 10.2 Go Best Practices
- [Effective Go](https://golang.org/doc/effective_go)
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)

### 10.3 Tools
- [Echo Framework](https://echo.labstack.com/)
- [GORM](https://gorm.io/)
- [Viper](https://github.com/spf13/viper)
- [Zap Logger](https://github.com/uber-go/zap)
- [OpenTelemetry Go](https://opentelemetry.io/docs/instrumentation/go/)

---

## Phụ Lục: Commands Cheat Sheet

```bash
# Development
make run-catalogwriteservice
make run-catalogreadservice
make run-orderservice

# Building
make build
make build-docker

# Testing
make test
make test-unit
make test-integration
make test-e2e

# Code Quality
make lint
make format
make swagger

# Database
make migrate-up-catalogwriteservice
make migrate-down-catalogwriteservice
make migrate-up-orderservice

# Docker
docker-compose up -d
docker-compose ps
docker-compose logs -f {service-name}
docker-compose down

# Debugging
docker exec -it postgres psql -U postgres -d catalogwritedb
docker exec -it mongodb mongosh
docker exec -it redis redis-cli
```

---

**Cập nhật lần cuối:** 2025-11-11  
**Phiên bản:** 1.0.0  
**Tác giả:** Development Team
