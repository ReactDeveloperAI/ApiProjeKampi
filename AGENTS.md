# AI Asistanı İçin Proje Dokümantasyonu ve Kurallar (AGENTS.md)

Bu dosya, bu projede kod yazan yapay zeka asistanları için mimari yapıyı, kod standartlarını ve kuralları belirtir. Yapay zeka bu dosyayı okuyarak projeye uygun kod üretmelidir.

## Proje Yapısı ve Teknoloji
Bu proje **.NET Web API** (`ApiProjeKampi.WebApi`) ve **MVC Web UI** (`ApiProjeKampi.WebUI`) içeren bir .NET Solution'ıdır.

**Mevcut Mimari:**
- **N-Layer veya Clean Architecture DEĞİLDİR.** Tek katmanlı, basit ve doğrudan bir yapı kullanılmaktadır.
- Servis (Business) katmanı yoktur. İş mantığı doğrudan Controller içinde `Context` kullanılarak yazılır.

### Klasörlerin Görevleri (`ApiProjeKampi.WebApi`)
- **Context**: Entity Framework Core `DbContext` sınıfı (`ApiContext`) burada bulunur.
- **Controllers**: API endpoint'leri buradadır.
- **Entities**: Veritabanı tablolarına karşılık gelen saf sınıflar.
- **Dtos**: (Data Transfer Objects) Create/Update işlemleri için kullanılan modeller.
- **Mapping**: AutoMapper profilleri (`MapProfile` vb.).
- **ValidationRules**: FluentValidation sınıfları.

## Kodlama Kuralları (Strict Rules)

Yapay zeka asistanı aşağıdaki kurallara **kesinlikle** uymalıdır:

1.  **VERİ ERİŞİMİ (DATA ACCESS):**
    *   ❌ **ASLA** "Temp Data", "Mock Data" veya `new List<...>` oluşturma.
    *   ✅ **HER ZAMAN** Dependency Injection ile gelen `ApiContext`'i kullan.
    *   ✅ Veritabanı işlemleri için `_context.TabloAdi.Method()` formatını kullan (Örn: `_context.Categories.ToList()`).

2.  **DEPENDENCY INJECTION (DI):**
    *   ❌ Sınıfları metot içinde `new ClassName()` ile oluşturma.
    *   ✅ Constructor Injection kullan.
    *   Örnek:
        ```csharp
        private readonly ApiContext _context;
        private readonly IMapper _mapper;
        public CategoriesController(ApiContext context, IMapper mapper)
        {
            _context = context;
            _mapper = mapper;
        }
        ```

3.  **MAPPING (HARİTALAMA):**
    *   ✅ Create ve Update işlemleri için **DTO** kullan.
    *   ✅ Manuel mapping (`entity.Name = dto.Name`) yerine **AutoMapper** (`_mapper.Map<Entity>(dto)`) kullan.

4.  **SPAGETTİ KODDAN KAÇINMA:**
    *   Kodun mevcut yapısına sadık kal. Projede Repository veya Service katmanı olmadığı için, gereksiz soyutlama katmanları (interface, service vb.) uydurma.
    *   Controller içinde doğrudan `_context` kullanılması bu proje için **doğru** kabul edilmiştir (Kullanıcının tercihi budur).

## Örnek Doğru Kod Yapısı (Referans)

```csharp
[Route("api/[controller]")]
[ApiController]
public class ProductsController : ControllerBase
{
    private readonly ApiContext _context;
    private readonly IMapper _mapper;

    public ProductsController(ApiContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    [HttpGet]
    public IActionResult ListProducts()
    {
        // Doğrudan context kullanımı
        var values = _context.Products.ToList();
        return Ok(values);
    }

    [HttpPost]
    public IActionResult CreateProduct(CreateProductDto createProductDto)
    {
        // AutoMapper kullanımı
        var product = _mapper.Map<Product>(createProductDto);
        _context.Products.Add(product);
        _context.SaveChanges();
        return Ok("Ürün eklendi");
    }
}
```
