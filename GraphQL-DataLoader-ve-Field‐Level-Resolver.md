# GraphQL DataLoader ve Field-Level Resolver Teknik Dokümantasyonu

## 1. Giriş

Bu dokümantasyon, GraphQL'de **N+1 problem**ini çözmek ve **performans optimizasyonu** sağlamak için kullanılan **DataLoader** ve **Field-Level Resolver** kavramlarını açıklar.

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