# 🍽️ Restaurant Management — C# ORM Task

## 📌 Task

C# və Entity Framework Core istifadə edərək **Restaurant Management System** hazırlayın.

---

## 1. Entity-lər

Aşağıdakı entity-ləri yaradın:

### Restaurant

```text
Id
Name
Address
Phone
CreatedAt
IsActive
```

### Category

```text
Id
Name
Description
```

### Product

```text
Id
Name
Description
Price
Stock
CategoryId
CreatedAt
IsActive
```

### Customer

```text
Id
FirstName
LastName
Email
Phone
CreatedAt
```

### Order

```text
Id
CustomerId
OrderDate
Status
TotalAmount
```

### OrderItem

```text
Id
OrderId
ProductId
Quantity
UnitPrice
```

### OrderStatus

```text
Pending
Preparing
Ready
Completed
Cancelled
```

---

## 2. DTO-lar

Aşağıdakı DTO-ları yaradın:

```text
CreateProductDto
UpdateProductDto
ProductResponseDto

CreateCategoryDto
UpdateCategoryDto
CategoryResponseDto

CreateCustomerDto
UpdateCustomerDto
CustomerResponseDto

CreateOrderDto
OrderResponseDto
OrderItemResponseDto
```

---

## 3. Repository Layer

Aşağıdakı repository-ləri yaradın:

```text
IProductRepository
ProductRepository

ICategoryRepository
CategoryRepository

ICustomerRepository
CustomerRepository

IOrderRepository
OrderRepository
```

Əsas metodlar:

```text
GetByIdAsync()
GetAllAsync()
AddAsync()
UpdateAsync()
DeleteAsync()
```

---

## 4. Service Layer

Aşağıdakı service-ləri yaradın:

```text
IProductService
ProductService

ICategoryService
CategoryService

ICustomerService
CustomerService

IOrderService
OrderService
```

Business logic Service Layer-də yerləşməlidir.

---

## 5. Product CRUD

Product üçün tam CRUD hazırlayın:

```text
Create
Get All
Get By Id
Update
Delete
```

---

## 6. Product Filtering

Aşağıdakı filter-ləri dəstəkləyin:

```text
categoryId
minPrice
maxPrice
search
```

---

## 7. Sorting

Aşağıdakı sort seçimlərini əlavə edin:

```text
Price Ascending
Price Descending
Name Ascending
Name Descending
```

---

## 8. Pagination

Product pagination yaradın:

```text
page
pageSize
```

Response:

```text
Items
Page
PageSize
TotalCount
TotalPages
```

---

## 9. LINQ

Database-də minimum **30 Product** yaradın.

Aşağıdakı LINQ query-lərini yazın:

1. Qiyməti 10-dan böyük Product-ları tapın.
2. Stock-u 0 olan Product-ları tapın.
3. Ən bahalı 5 Product-u tapın.
4. Ən ucuz 5 Product-u tapın.
5. Adında `"pizza"` keçən Product-ları tapın.
6. Category-yə görə Product sayını hesablayın.
7. Orta Product qiymətini hesablayın.
8. Ən bahalı Product-u tapın.
9. Hər Category üçün `CategoryName`, `ProductCount`, `AveragePrice` qaytarın.
10. `Select()` istifadə edərək yalnız lazım olan məlumatları qaytarın.

---

## 10. Order Sistemi

Customer yeni Order yarada bilməlidir.

Order yaradılarkən:

- Customer mövcudluğunu yoxlayın.
- Product-ların mövcudluğunu yoxlayın.
- Stock-u yoxlayın.
- Product qiymətlərini database-dən götürün.
- Order yaradın.
- OrderItem-ları yaradın.
- UnitPrice-i database-dən götürün.
- TotalAmount hesablayın.
- Stock-u azaldın.

---

## 11. Order Total

Məsələn:

```text
Pizza     12 AZN × 2 = 24 AZN
Burger     8 AZN × 1 = 8 AZN
Cola       2 AZN × 3 = 6 AZN

Total = 38 AZN
```

`TotalAmount` client tərəfindən göndərilməməlidir.

Backend özü hesablamalıdır.

---

## 12. Stock Management

```text
Stock = 10
Quantity = 3
```

Order-dan sonra:

```text
Stock = 7
```

Stock kifayət etmirsə Order yaradılmamalıdır.

---

## 13. Order Status

Normal flow:

```text
Pending
   ↓
Preparing
   ↓
Ready
   ↓
Completed
```

Business rule-lar yaradın.

`Completed` olan Order yenidən `Pending` vəziyyətinə qaytarılmamalıdır.

`Cancelled` üçün də uyğun business rule yaradın.

---

## 14. Transaction

Order yaradılarkən bütün əməliyyatlar transaction daxilində aparılmalıdır:

```text
Create Order
      ↓
Create OrderItems
      ↓
Decrease Stock
      ↓
Calculate Total
      ↓
Save Changes
```

Əməliyyatlardan biri uğursuz olarsa bütün dəyişikliklər rollback edilməlidir.

---

## 15. Order Details

Order haqqında aşağıdakı məlumatları qaytarın:

```text
Order Id
Customer
Order Date
Status
Products
Quantity
UnitPrice
TotalAmount
```

`Include()` / `ThenInclude()` və ya `Select()` projection istifadə edin.

---

## 16. Async / Await

Database əməliyyatlarında asynchronous metodlardan istifadə edin:

```text
ToListAsync()
FirstOrDefaultAsync()
SingleOrDefaultAsync()
AnyAsync()
CountAsync()
SaveChangesAsync()
```

---

## 17. Dependency Injection

DI ilə qeydiyyatdan keçirin:

```text
DbContext
Repositories
Services
```

Constructor Injection istifadə edin.

Manual object creation etməyin.

---

## 18. Exception Handling

Aşağıdakı custom exception-ları yaradın:

```text
NotFoundException
ValidationException
InsufficientStockException
InvalidOrderStatusException
```

---

## 19. Soft Delete

Product silinərkən fiziki silinməməlidir:

```text
IsActive = false
```

Normal Product query-lərində yalnız:

```text
IsActive == true
```

olan Product-lar göstərilməlidir.

---
.
.
.
.
.
.
.
.
..
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
.
YENI TASKKK

# StockMaster – Məhsul və Anbar İdarəetmə Sistemi

## 1. Layihənin məqsədi

StockMaster məhsulların idarə olunması, anbar sayının izlənilməsi, qiymətlərin yenilənməsi və satış əməliyyatlarının qeydiyyatı üçün hazırlanmış ASP.NET Core MVC layihəsidir.

Layihədə heç bir Database istifadə edilməyəcək.

Bütün məlumatlar In-Memory Storage vasitəsilə saxlanılacaq.

Entity-lər arasında heç bir əlaqə olmayacaq.

---

## 2. Texnologiyalar

- C#
- ASP.NET Core MVC
- Dependency Injection
- LINQ
- DTO
- ViewModel
- Data Annotations
- Bootstrap 5
- In-Memory Storage

---

## 3. Layihənin strukturu

```text
StockMaster/
│
├── Controllers/
│   ├── ProductController.cs
│   ├── CategoryController.cs
│   └── SaleController.cs
│
├── Models/
│   ├── Product.cs
│   ├── Category.cs
│   └── Sale.cs
│
├── DTOs/
│   ├── Product/
│   ├── Category/
│   └── Sale/
│
├── ViewModels/
│   └── DashboardViewModel.cs
│
├── Services/
│   ├── Interfaces/
│   │   ├── IProductService.cs
│   │   ├── ICategoryService.cs
│   │   └── ISaleService.cs
│   │
│   ├── ProductService.cs
│   ├── CategoryService.cs
│   └── SaleService.cs
│
├── Storage/
│   └── InMemoryDatabase.cs
│
├── Views/
│   ├── Product/
│   ├── Category/
│   ├── Sale/
│   ├── Dashboard/
│   └── Shared/
│
└── Program.cs
```

---

# 4. Entity-lər

## 4.1 Product

Property-lər:

- Id
- Name
- Description
- Price
- Stock
- Brand
- CreatedAt
- UpdatedAt
- IsActive

## 4.2 Category

Property-lər:

- Id
- Name
- Description
- CreatedAt
- IsActive

## 4.3 Sale

Property-lər:

- Id
- ProductName
- Quantity
- UnitPrice
- TotalPrice
- SaleDate
- SaleStatus
- CustomerName

Qeyd: Sale daxilində ProductId olmayacaq. ProductName və UnitPrice satış zamanı ayrıca saxlanılacaq.

---

# 5. Enum

## SaleStatus

- Pending
- Completed
- Cancelled

---

# 6. Product Management

Aşağıdakı funksiyaları reallaşdır:

- Yeni məhsul yaratmaq.
- Bütün məhsulları göstərmək.
- ID ilə məhsul tapmaq.
- Məhsulu redaktə etmək.
- Məhsulu deaktiv etmək.
- Məhsulun qiymətini dəyişmək.
- Məhsulun stokunu yeniləmək.
- Məhsulları adına görə axtarmaq.
- Məhsulları markasına görə filter etmək.
- Yalnız aktiv məhsulları göstərmək.
- Stoku 0 olan məhsulları göstərmək.
- Qiymətə görə sıralamaq.
- Stoka görə sıralamaq.

### Validation

- Məhsulun adı boş ola bilməz.
- Qiymət 0-dan böyük olmalıdır.
- Stock mənfi ola bilməz.
- Brand boş ola bilməz.

---

# 7. Category Management

Aşağıdakı funksiyaları reallaşdır:

- Yeni kateqoriya yaratmaq.
- Bütün kateqoriyaları göstərmək.
- ID ilə kateqoriya tapmaq.
- Kateqoriyanı redaktə etmək.
- Kateqoriyanı deaktiv etmək.
- Kateqoriyaya görə axtarış etmək.

### Validation

- Kateqoriya adı boş ola bilməz.
- Eyni adda iki aktiv kateqoriya yaratmaq olmaz.

---

# 8. Sale Management

Aşağıdakı funksiyaları reallaşdır:

- Yeni satış yaratmaq.
- Bütün satışları göstərmək.
- ID ilə satış tapmaq.
- Satışı ləğv etmək.
- Satışları tarixə görə filter etmək.
- Satışları qiymətə görə sıralamaq.
- Tamamlanmış satışları göstərmək.
- Ləğv edilmiş satışları göstərmək.
- Müştəri adına görə axtarış etmək.

### Business Logic

- Quantity 0-dan böyük olmalıdır.
- UnitPrice 0-dan böyük olmalıdır.
- TotalPrice avtomatik hesablanmalıdır.
- CustomerName boş ola bilməz.
- Ləğv edilmiş satış yenidən tamamlanmış hesab edilməməlidir.

TotalPrice hesablanması:

TotalPrice = Quantity * UnitPrice

Qeyd: Satış yaradılarkən məhsulun adı və qiyməti istifadəçi tərəfindən daxil ediləcək. Məhsul ilə satış arasında əlaqə yaradılmayacaq.

---

# 9. Dashboard

Dashboard aşağıdakı statistikaları göstərməlidir:

- Ümumi məhsul sayı.
- Aktiv məhsulların sayı.
- Deaktiv məhsulların sayı.
- Ümumi kateqoriya sayı.
- Ümumi satış sayı.
- Tamamlanmış satış sayı.
- Ləğv edilmiş satış sayı.
- Ümumi satış məbləği.
- Stoku bitmiş məhsulların sayı.

Bütün məlumatları DashboardViewModel vasitəsilə View-ə ötür.

---

# 10. Search, Filter, Sorting və Pagination

Bütün məhsullar üçün aşağıdakı imkanları yarat:

### Search
- Məhsul adına görə axtarış.
- Marka adına görə axtarış.

### Filter
- Aktiv və deaktiv məhsullar.
- Minimum və maksimum qiymət.
- Stok vəziyyəti.

### Sorting
- Ada görə A-Z.
- Ada görə Z-A.
- Qiymət artan.
- Qiymət azalan.
- Stok artan.
- Stok azalan.

### Pagination

Aşağıdakı property-lərdən istifadə et:

- PageNumber
- PageSize
- TotalCount
- TotalPages
- HasPreviousPage
- HasNextPage

---

# 11. Arxitektura tələbləri

1. Controller daxilində Business Logic yazma.
2. Business Logic Service daxilində olmalıdır.
3. Hər Service üçün Interface yarat.
4. Dependency Injection istifadə et.
5. Create və Update əməliyyatlarında DTO istifadə et.
6. Lazım olan yerlərdə ViewModel istifadə et.
7. Data Annotations tətbiq et.
8. ModelState.IsValid yoxlaması apar.
9. LINQ istifadə et.
10. Kod təkrarından qaç.
11. Repository Pattern istifadə etmək məcburi deyil.
12. Database və Entity Framework istifadə etmək olmaz.

---

# 12. InMemoryDatabase

InMemoryDatabase class-ı yarat.

Aşağıdakı kolleksiyaları saxla:

- List<Product>
- List<Category>
- List<Sale>

Tələblər:

- Başlanğıc məlumatları əlavə et.
- Hər Entity üçün ID unikal olsun.
- ID-lər ardıcıl artsın.
- Bütün Service-lər eyni Storage-dan istifadə et.
- Dependency Injection vasitəsilə Singleton qeydiyyatı apar.
- Proqram bağlandıqda məlumatların silinməsi problem deyil.

---

# 13. MVC Views

Hər bölmə üçün aşağıdakı səhifələri yarat:

## Product Views

- Index.cshtml
- Create.cshtml
- Edit.cshtml
- Details.cshtml

## Category Views

- Index.cshtml
- Create.cshtml
- Edit.cshtml
- Details.cshtml

## Sale Views

- Index.cshtml
- Create.cshtml
- Details.cshtml

## Dashboard Views

- Index.cshtml

### MVC tələbləri

- Bootstrap 5 ilə Admin Panel yarat.
- Formlar vasitəsilə məlumat əlavə et.
- Validation xətalarını istifadəçiyə göstər.
- Məhsulları HTML Table daxilində göstər.
- Search və Filter üçün form yarat.
- Pagination düymələri əlavə et.
- Silmə əvəzinə deaktiv etmə funksiyasından istifadə et.

---

# 14. Bonus tapşırıqlar

Əsas layihəni bitirdikdən sonra:

- Custom Exception yarat.
- Global Exception Handling əlavə et.
- Custom Validation Attribute yaz.
- Generic Pagination Response yarat.
- Unit Test yaz.
- Async Service metodları yarat.
- Dashboard üçün qrafiklər əlavə et.

---

# 15. Qiymətləndirmə

| Bölmə | Bal |
|---|---:|
| Entity dizaynı | 5 |
| Product Management | 20 |
| Category Management | 10 |
| Sale Management | 15 |
| Search, Filter, Sorting | 10 |
| Pagination | 10 |
| Dashboard | 5 |
| MVC Views | 10 |
| Service + Interface + DI | 10 |
| Validation və Code Quality | 5 |
| **Cəmi** | **100** |

---

# 16. Layihənin yekun məqsədi

Layihəni bitirdikdən sonra aşağıdakı mövzuları praktiki şəkildə mənimsəmiş olmalısan:

- ASP.NET Core MVC
- Controller və Action
- Razor Views
- Model Binding
- DTO və ViewModel
- Dependency Injection
- Service Layer
- Interface
- LINQ
- CRUD
- Validation
- Search və Pagination
- In-Memory Storage

**Əsas məqsəd:** Database və mürəkkəb Entity əlaqələri olmadan tam işlək ASP.NET Core MVC Backend layihəsi yaratmaq.
