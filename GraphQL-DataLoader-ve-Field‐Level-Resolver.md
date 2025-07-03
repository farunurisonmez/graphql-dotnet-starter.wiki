# GraphQL DataLoader ve Field-Level Resolver Teknik Dokümantasyonu

## 1. Giriş

Bu dokümantasyon, GraphQL'de **N+1 problem**ini çözmek ve **performans optimizasyonu** sağlamak için kullanılan **DataLoader** ve **Field-Level Resolver** kavramlarını açıklar.

```mermaid
sequenceDiagram
    participant Client
    participant GraphQL as GraphQL Engine
    participant Query as Query Resolver
    participant ProductService as Product Service
    participant ProductType as Product Type
    participant FieldResolver as Field Resolver
    participant DataLoader as DataLoader
    participant FavoriteService as Favorite Service
    participant Cache as DataLoader Cache
    
    Note over Client,Cache: Scenario 1: isFavorite field YOK
    
    Client->>GraphQL: query { products { id, name } }
    GraphQL->>Query: GetProducts(userId, searchTerm)
    Query->>ProductService: SearchProductsAsync(searchTerm)
    ProductService-->>Query: List<Product>
    Query-->>GraphQL: List<Product>
    GraphQL-->>Client: Response
    
    Note over Client,Cache: ✅ Favorite Service ÇAĞRILMAZ
    
    Note over Client,Cache: Scenario 2: isFavorite field VAR
    
    Client->>GraphQL: query { products { id, name, isFavorite } }
    GraphQL->>Query: GetProducts(userId, searchTerm)
    Query->>ProductService: SearchProductsAsync(searchTerm)
    ProductService-->>Query: List<Product>
    Query-->>GraphQL: List<Product>
    
    Note over GraphQL,FieldResolver: Field Resolution Phase
    
    GraphQL->>ProductType: Resolve isFavorite field
    ProductType->>FieldResolver: GetIsFavoriteAsync()
    FieldResolver->>FieldResolver: Get userId from context
    FieldResolver->>DataLoader: LoadAsync(userId)
    
    DataLoader->>Cache: Check cache for userId
    Cache-->>DataLoader: Cache MISS
    
    Note over DataLoader,FavoriteService: Batch Processing
    
    DataLoader->>DataLoader: Collect batch requests
    DataLoader->>FavoriteService: GetFavoriteProductIdsAsync(userId)
    FavoriteService-->>DataLoader: List<string> favoriteIds
    DataLoader->>Cache: Store in cache
    DataLoader-->>FieldResolver: List<string> favoriteIds
    
    FieldResolver->>FieldResolver: Check if product.Id in favoriteIds
    FieldResolver-->>ProductType: boolean isFavorite
    ProductType-->>GraphQL: boolean isFavorite
    GraphQL-->>Client: Response with isFavorite
    
    Note over Client,Cache: Scenario 3: Second request (Cache HIT)
    
    Client->>GraphQL: query { products { id, name, isFavorite } }
    GraphQL->>Query: GetProducts(userId, searchTerm)
    Query->>ProductService: SearchProductsAsync(searchTerm)
    ProductService-->>Query: List<Product>
    Query-->>GraphQL: List<Product>
    
    GraphQL->>ProductType: Resolve isFavorite field
    ProductType->>FieldResolver: GetIsFavoriteAsync()
    FieldResolver->>DataLoader: LoadAsync(userId)
    DataLoader->>Cache: Check cache for userId
    Cache-->>DataLoader: Cache HIT! 🎯
    DataLoader-->>FieldResolver: List<string> favoriteIds (from cache)
    FieldResolver-->>ProductType: boolean isFavorite
    ProductType-->>GraphQL: boolean isFavorite
    GraphQL-->>Client: Response with isFavorite
    
    Note over Client,Cache: ✅ Favorite Service ÇAĞRILMAZ (Cache'den geldi)
    
    rect rgb(255, 245, 238)
        Note over Client,Cache: Performance Benefits:<br/>- Conditional service calls<br/>- Batch processing<br/>- Caching mechanism<br/>- N+1 problem eliminated
    end
```

## 2. Problem Tanımı

### 2.1 N+1 Problemi Nedir?

```
1. Ana query: 10 product getir
2. Her product için: Bu product favori mi? (10 ayrı sorgu)
Total: 1 + 10 = 11 sorgu
```

### 2.2 Gereksiz Servis Çağrıları

```graphql
# Sadece id ve name istiyorum
query {
  products(userId: "user-123", searchTerm: "phone") {
    id
    name
    # isFavorite yok ama yine de favorite servisine çağrı yapılıyor!
  }
}
```

## 3. Çözüm Yaklaşımı

### 3.1 Field-Level Resolver
- Her GraphQL field için ayrı resolver tanımlama
- Sadece istenen field'lar için resolver çalıştırma
- Conditional loading sağlama

### 3.2 DataLoader Pattern
- Batch processing ile N+1 problemini çözme
- Aynı tipte birden fazla veri isteğini birleştirme
- Caching ile performans artırma

## 4. Teknik Implementasyon

### 4.1 Eski Yaklaşım (Problematik)

```csharp
public class Query
{
    public async Task<List<Product>> GetProducts(string userId, string searchTerm)
    {
        var products = await _productService.SearchProductsAsync(searchTerm);
        var favorites = await _favoriteService.GetFavoriteProductIdsAsync(userId); // Her zaman çağrılıyor!
        
        foreach (var product in products)
        {
            product.IsFavorite = favorites.Contains(product.Id); // N+1 değil ama gereksiz
        }
        
        return products;
    }
}
```

**Problemler:**
- `isFavorite` field'i istenmese bile favorite servisine çağrı yapılıyor
- Tight coupling
- Gereksiz network/database çağrıları

### 4.2 Yeni Yaklaşım (Optimized)

#### 4.2.1 Product Model Sadeleştirme
```csharp
public class Product
{
    public string Id { get; set; } = default!;
    public string Name { get; set; } = default!;
    // IsFavorite kaldırıldı - resolver ile handle edilecek
}
```

#### 4.2.2 DataLoader Implementasyonu
```csharp
public class FavoriteDataLoader : BatchDataLoader<string, List<string>>
{
    private readonly IFavoriteService _favoriteService;

    public FavoriteDataLoader(IFavoriteService favoriteService, IBatchScheduler batchScheduler) 
        : base(batchScheduler)
    {
        _favoriteService = favoriteService;
    }

    protected override async Task<IReadOnlyDictionary<string, List<string>>> LoadBatchAsync(
        IReadOnlyList<string> keys, 
        CancellationToken cancellationToken)
    {
        // Batch processing: Birden fazla userId'yi tek seferde işle
        var result = new Dictionary<string, List<string>>();
        
        foreach (var userId in keys)
        {
            var favorites = await _favoriteService.GetFavoriteProductIdsAsync(userId);
            result[userId] = favorites;
        }

        return result;
    }
}
```

#### 4.2.3 Field-Level Resolver
```csharp
public class ProductType : ObjectType<Product>
{
    protected override void Configure(IObjectTypeDescriptor<Product> descriptor)
    {
        descriptor.Field(p => p.Id);
        descriptor.Field(p => p.Name);
        
        // Conditional field - sadece istendiğinde çalışır
        descriptor.Field("isFavorite")
            .Type<BooleanType>()
            .ResolveWith<ProductResolvers>(r => r.GetIsFavoriteAsync(default!, default!, default!));
    }
}

public class ProductResolvers
{
    public async Task<bool> GetIsFavoriteAsync(
        [Parent] Product product, 
        [Service] FavoriteDataLoader favoriteDataLoader,
        IResolverContext context)
    {
        // Context'den userId'yi al
        var userId = context.ContextData["userId"]?.ToString() ?? "default";
        
        // DataLoader ile batch request
        var favorites = await favoriteDataLoader.LoadAsync(userId);
        
        return favorites.Contains(product.Id);
    }
}
```

## 5. Akış Diyagramı

### 5.1 Eski Yaklaşım Akışı
```
[GraphQL Query] 
    ↓
[GetProducts Resolver]
    ↓
[Product Service] ← Her zaman çağrılır
    ↓
[Favorite Service] ← Her zaman çağrılır (Gereksiz!)
    ↓
[Response]
```

### 5.2 Yeni Yaklaşım Akışı
```
[GraphQL Query] 
    ↓
[GetProducts Resolver]
    ↓
[Product Service] ← Her zaman çağrılır
    ↓
[Field Selection Check] ← isFavorite field'i var mı?
    ↓ (Evet)
[IsFavorite Resolver] ← Sadece gerektiğinde çağrılır
    ↓
[DataLoader] ← Batch processing
    ↓
[Favorite Service] ← Optimize edilmiş çağrı
    ↓
[Response]
```

## 6. DataLoader Nasıl Çalışır?

### 6.1 Batching Mekanizması

```
Request 1: LoadAsync("user-123") 
Request 2: LoadAsync("user-456")
Request 3: LoadAsync("user-123") ← Cache'den dönecek

DataLoader bunları birleştirir:
↓
LoadBatchAsync(["user-123", "user-456"])
↓
Tek seferde 2 kullanıcı için veri çeker
↓
Cache'e kaydeder
```

### 6.2 Execution Timeline

```
Time 1: Query gelir
Time 2: GetProducts resolver çalışır
Time 3: Her product için isFavorite resolver çalışır
Time 4: DataLoader requestleri toplar (batching)
Time 5: LoadBatchAsync çalışır (tek seferde tüm userId'ler)
Time 6: Sonuçlar cache'e kaydedilir
Time 7: Her resolver cache'den sonuç alır
```

## 7. Performans Karşılaştırması

### 7.1 Eski Yaklaşım
```
Query: 10 product, isFavorite field'i YOK
Servis Çağrıları: 
- Product Service: 1 çağrı
- Favorite Service: 1 çağrı (GEREKSIZ!)
Total: 2 çağrı
```

### 7.2 Yeni Yaklaşım
```
Query: 10 product, isFavorite field'i YOK
Servis Çağrıları: 
- Product Service: 1 çağrı
- Favorite Service: 0 çağrı (AKILLI!)
Total: 1 çağrı
```

### 7.3 isFavorite Field'i Olan Durumda
```
Query: 10 product, isFavorite field'i VAR
Eski Yaklaşım: 2 çağrı
Yeni Yaklaşım: 2 çağrı (ama optimize edilmiş)
```

## 8. Kod Örnekleri

### 8.1 isFavorite Field'i Olmayan Query
```graphql
query {
  products(userId: "user-123", searchTerm: "phone") {
    id
    name
    # isFavorite yok - favorite servisine çağrı YOK!
  }
}
```

**Sonuç:** Sadece Product Service çağrılır.

### 8.2 isFavorite Field'i Olan Query
```graphql
query {
  products(userId: "user-123", searchTerm: "phone") {
    id
    name
    isFavorite  # Bu field var - favorite servisine çağrı VAR!
  }
}
```

**Sonuç:** Product Service + Favorite Service çağrılır.

## 9. Dependency Injection Configuration

```csharp
public static void ConfigureServices(this WebApplicationBuilder builder)
{
    builder.Services.AddSingleton<IProductSearchService, ProductSearchService>();
    builder.Services.AddSingleton<IFavoriteService, FavoriteService>();
    
    builder.Services.AddGraphQLServer()
        .AddQueryType<Query>()
        .AddType<ProductType>()           // Custom type registration
        .AddDataLoader<FavoriteDataLoader>(); // DataLoader registration
}
```

## 10. Debug ve Monitoring

### 10.1 Console Logları
```
[DEBUG] GetProducts called with userId: user-123, searchTerm: phone
[DEBUG] IsFavorite resolver called for product: 1
[DEBUG] Using userId: user-123
[DEBUG] DataLoader called with keys: user-123
[DEBUG] FavoriteService called for userId: user-123
```

### 10.2 Log Analizi
- `GetProducts called` → Her zaman görülür
- `IsFavorite resolver called` → Sadece field istendiğinde görülür
- `DataLoader called` → Batch processing başladığında görülür
- `FavoriteService called` → Gerçek servis çağrısı yapıldığında görülür

## 11. Best Practices

### 11.1 Field-Level Resolver
✅ **Doğru:**
```csharp
// Sadece istenen field'lar için resolver tanımla
descriptor.Field("isFavorite")
    .ResolveWith<ProductResolvers>(r => r.GetIsFavoriteAsync(...));
```

❌ **Yanlış:**
```csharp
// Model'de property tanımlayıp root resolver'da set etmek
product.IsFavorite = favorites.Contains(product.Id);
```

### 11.2 DataLoader
✅ **Doğru:**
```csharp
// Batch processing ile optimize et
protected override async Task<IReadOnlyDictionary<string, List<string>>> LoadBatchAsync(...)
```

❌ **Yanlış:**
```csharp
// Her request için ayrı servis çağrısı
var favorites = await _favoriteService.GetFavoriteProductIdsAsync(userId);
```

### 11.3 Context Management
✅ **Doğru:**
```csharp
// Root resolver'da context'e kaydet
context.ContextData["userId"] = userId;
```

❌ **Yanlış:**
```csharp
// Hard-coded values
var userId = "user-123";
```

## 12. Troubleshooting

### 12.1 Common Issues

**Problem:** Field resolver çalışmıyor
**Çözüm:** `AddType<ProductType>()` eklemeyi unutmayın

**Problem:** DataLoader register edilmemiş
**Çözüm:** `AddDataLoader<FavoriteDataLoader>()` eklemeyi unutmayın

**Problem:** UserId null geliyor
**Çözüm:** Context'e kaydetmeyi unutmayın

## 13. Sonuç

Bu implementasyon ile:
- ✅ Gereksiz servis çağrıları elimine edildi
- ✅ N+1 problem çözüldü
- ✅ Performance optimize edildi
- ✅ Code maintainability arttı
- ✅ GraphQL best practices uygulandı

**Kritik Noktalar:**
1. Field-level resolver sadece istenen field'lar için çalışır
2. DataLoader batch processing ile optimize eder
3. Context management ile data sharing sağlanır
4. Proper DI registration gereklidir

```mermaid
graph TD
    A[GraphQL Query] --> B{isFavorite field var mı?}
    
    B -->|Hayır| C[GetProducts Resolver]
    B -->|Evet| D[GetProducts Resolver + Field Resolver]
    
    C --> E[Product Service]
    E --> F[Products List]
    F --> G[Response - Favorite Service ÇAĞRILMAZ]
    
    D --> H[Product Service]
    H --> I[Products List]
    I --> J[ProductType Field Resolver]
    J --> K[Context'den userId al]
    K --> L[DataLoader.LoadAsync]
    L --> M{Cache'de var mı?}
    
    M -->|Evet| N[Cache'den dön]
    M -->|Hayır| O[BatchDataLoader]
    
    O --> P[LoadBatchAsync]
    P --> Q[Favorite Service]
    Q --> R[Batch Results]
    R --> S[Cache'e kaydet]
    S --> T[Response]
    N --> T
    
    style A fill:#e1f5fe
    style G fill:#c8e6c9
    style T fill:#c8e6c9
    style Q fill:#ffcdd2
    style E fill:#fff3e0
    
    classDef service fill:#ff9800,stroke:#333,stroke-width:2px
    classDef cache fill:#4caf50,stroke:#333,stroke-width:2px
    classDef resolver fill:#2196f3,stroke:#333,stroke-width:2px
    
    class E,Q service
    class M,N,S cache
    class C,D,J,O resolver
```