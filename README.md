# 🍽️ Restaurant Management Backend

## 📌 Task haqqında

Bu layihədə **C# Backend + Entity Framework Core + SQL Server** istifadə edərək Restaurant Management System hazırlanmalıdır.

Məqsəd bu mövzuları praktiki şəkildə təkrar etməkdir:

- C# OOP
- Classes & Interfaces
- Collections
- LINQ
- Async / Await
- Entity Framework Core
- ORM
- SQL Server
- Database Relationships
- DTO
- Repository Pattern
- Service Layer
- Dependency Injection
- CRUD
- Pagination
- Filtering & Sorting
- Transactions
- Exception Handling
- Business Logic

> ⚠️ Hazır kodu copy-paste etmək əvəzinə bütün hissələri özünüz yazmağa çalışın.

---

# 🛠️ Texnologiyalar

- C#
- .NET
- Entity Framework Core
- SQL Server
- LINQ
- Git / GitHub

---

# 📂 1. Entity-lər

Aşağıdakı entity-ləri yaradın.

## Restaurant

```text
Id
Name
Address
Phone
CreatedAt
IsActive
```

## Category

```text
Id
Name
Description
```

## Product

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

## Customer

```text
Id
FirstName
LastName
Email
Phone
CreatedAt
```

## Order

```text
Id
CustomerId
OrderDate
Status
TotalAmount
```

## OrderItem

```text
Id
OrderId
ProductId
Quantity
UnitPrice
```

## OrderStatus

Enum yaradın:

```text
Pending
Preparing
Ready
Completed
Cancelled
```

---

# 🔗 2. Database Relationships

Aşağıdakı əlaqələri EF Core-da qurun:

```text
Category 1 -------- * Product

Customer 1 -------- * Order

Order 1 -------- * OrderItem

Product 1 -------- * OrderItem
```

Navigation Properties əlavə edin.

---

# 🗄️ 3. DbContext

`AppDbContext` yaradın.

Aşağıdakı `DbSet`-lər olmalıdır:

```text
Restaurant
Category
Product
Customer
Order
OrderItem
```

`OnModelCreating()` istifadə edərək:

- Primary Key
- Foreign Key
- Required fields
- MaxLength
- Decimal precision
- Relationships
- Delete behavior

konfiqurasiya edin.

---

# 🏗️ 4. Database

EF Core Migration istifadə edərək SQL Server database yaradın.

Migrations yaradın və database-i update edin.

Database-də əlaqələrin düzgün qurulduğunu yoxlayın.

---

# 📦 5. DTO-lar

Entity-ləri birbaşa istifadə etmək əvəzinə DTO-lar yaradın.

Minimum aşağıdakılar olmalıdır:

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

`ProductResponseDto` daxilində ən azı:

```text
Id
Name
Price
Stock
CategoryName
```

qaytarılmalıdır.

---

# 🗂️ 6. Repository Layer

Repository Pattern istifadə edin.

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

İstəyə görə Generic Repository də əlavə edə bilərsiniz:

```text
IGenericRepository<T>
GenericRepository<T>
```

---

# ⚙️ 7. Service Layer

Service layer yaradın:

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

Repository daxilində business logic yazmayın.

---

# 🍕 8. Product CRUD

Product üçün tam CRUD hazırlayın:

```text
Create
Get All
Get By Id
Update
Delete
```

Product yaradılarkən:

- Name boş ola bilməz
- Price 0-dan böyük olmalıdır
- Stock mənfi ola bilməz
- Category mövcud olmalıdır

---

# 🔎 9. Product Filtering

Product-lər üçün aşağıdakı filter-ləri dəstəkləyin:

```text
categoryId
minPrice
maxPrice
search
```

Məsələn:

```text
categoryId = 2
minPrice = 10
maxPrice = 50
search = pizza
```

---

# ↕️ 10. Sorting

Aşağıdakı sort seçimlərini əlavə edin:

```text
Price Ascending
Price Descending
Name Ascending
Name Descending
```

---

# 📄 11. Pagination

Product-lər üçün pagination yaradın.

Məsələn:

```text
page = 2
pageSize = 10
```

Nəticədə yalnız həmin səhifənin məlumatları qaytarılmalıdır.

Response-da aşağıdakı məlumatların olması tövsiyə olunur:

```text
Items
Page
PageSize
TotalCount
TotalPages
```

---

# 🧠 12. LINQ Tasks

Database-də minimum **30 Product** yaradın.

Aşağıdakı LINQ query-ləri yazın:

### Task 1

Qiyməti 10-dan böyük olan məhsulları tapın.

### Task 2

Stock-u 0 olan məhsulları tapın.

### Task 3

Ən bahalı 5 məhsulu tapın.

### Task 4

Ən ucuz 5 məhsulu tapın.

### Task 5

Adında `"pizza"` keçən məhsulları tapın.

### Task 6

Category-yə görə Product sayını hesablayın.

### Task 7

Orta Product qiymətini hesablayın.

### Task 8

Ən bahalı Product-u tapın.

### Task 9

Hər Category üçün:

```text
CategoryName
ProductCount
AveragePrice
```

qaytarın.

### Task 10

Yalnız lazım olan məlumatları `Select()` istifadə edərək qaytarın.

---

# 🛒 13. Order Sistemi

Customer yeni Order yarada bilməlidir.

Məsələn:

```text
CustomerId = 1

Products:

ProductId = 5
Quantity = 2

ProductId = 8
Quantity = 1

ProductId = 10
Quantity = 3
```

Backend aşağıdakı işləri özü görməlidir:

1. Customer mövcuddurmu?
2. Product-lar mövcuddurmu?
3. Stock kifayətdirmi?
4. Product qiymətlərini database-dən götürün.
5. Order yaradın.
6. OrderItem yaradın.
7. UnitPrice-i database-dəki qiymətdən götürün.
8. TotalAmount hesablayın.
9. Stock-u azaldın.

---

# 💰 14. Order Total

Məsələn:

```text
Pizza     12 AZN × 2 = 24 AZN
Burger     8 AZN × 1 = 8 AZN
Cola       2 AZN × 3 = 6 AZN
```

Nəticə:

```text
Total = 38 AZN
```

⚠️ `TotalAmount` client tərəfindən göndərilməməlidir.

Backend özü hesablamalıdır.

---

# 📦 15. Stock Management

Order yaradılarkən Product stock-u azaldılmalıdır.

Məsələn:

```text
Stock = 10
Quantity = 3
```

Order-dan sonra:

```text
Stock = 7
```

Əgər:

```text
Stock = 2
Quantity = 5
```

olarsa order yaradılmamalıdır.

Müvafiq exception qaytarılmalıdır.

---

# 🔄 16. Order Status

Order status dəyişdirilməsi üçün business logic yazın.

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

`Completed` olan Order yenidən `Pending` vəziyyətinə qaytarıla bilməz.

`Cancelled` üçün də uyğun business rule yaradın.

---

# 🔐 17. Transaction

Order yaradılarkən bütün əməliyyatlar transaction daxilində aparılmalıdır.

Məsələn:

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

Əməliyyatlardan biri uğursuz olarsa, bütün dəyişikliklər rollback edilməlidir.

---

# 🔗 18. Order Details

Bir Order haqqında məlumat tələb edildikdə:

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

qaytarılmalıdır.

Məsələn:

```text
Order Id: 15
Customer: Ali Veli
Status: Preparing

Pizza       x2    24 AZN
Burger      x1     8 AZN
Cola        x3     6 AZN

Total: 38 AZN
```

Burada `Include()` / `ThenInclude()` və ya `Select()` projection istifadə edin.

---

# 🔄 19. Async / Await

Database ilə əlaqəli bütün əməliyyatlar asynchronous olmalıdır.

Məsələn:

```text
ToListAsync()
FirstOrDefaultAsync()
SingleOrDefaultAsync()
AnyAsync()
CountAsync()
SaveChangesAsync()
```

istifadə edin.

---

# 💉 20. Dependency Injection

Aşağıdakı dependency-ləri DI ilə qeydiyyatdan keçirin:

```text
DbContext
Repositories
Services
```

Constructor Injection istifadə edin.

Service daxilində:

```text
new ProductRepository(...)
```

kimi manual object creation etməyin.

---

# ❌ 21. Exception Handling

Aşağıdakı custom exception-ları yaratmağınız tövsiyə olunur:

```text
NotFoundException
ValidationException
InsufficientStockException
InvalidOrderStatusException
```

Məsələn:

```text
Product not found
Customer not found
Category not found
Insufficient stock
Invalid order status
```

və s.

---

# 🗑️ 22. Soft Delete

Product silinəndə database-dən fiziki olaraq silinməməlidir.

Əvəzinə:

```text
IsActive = false
```

edilməlidir.

Normal Product query-lərində yalnız:

```text
IsActive == true
```

olan məhsullar göstərilməlidir.

Əlavə olaraq deleted products üçün ayrıca query yaradıla bilər.

---

# 📐 23. Project Structure

Layihəni aşağıdakı struktura yaxın qurun:

```text
RestaurantManagement
│
├── Domain
│   ├── Entities
│   ├── Enums
│   └── Exceptions
│
├── Application
│   ├── DTOs
│   ├── Interfaces
│   └── Services
│
├── Infrastructure
│   ├── Data
│   │   └── AppDbContext
│   └── Repositories
│
└── Presentation
```

---

# ⭐ Bonus Tasks

Əsas taskları bitirənlər əlavə olaraq:

### Bonus 1

Global Exception Handler əlavə edin.

### Bonus 2

FluentValidation istifadə edin.

### Bonus 3

AutoMapper əlavə edin.

### Bonus 4

Pagination üçün reusable generic response yaradın:

```text
PagedResult<T>
```

### Bonus 5

Repository-də specification/filter məntiqi tətbiq edin.

### Bonus 6

Unit Test yazın:

```text
ProductService
OrderService
```

üçün ən azı bir neçə test.

---

# ✅ Requirements

Layihədə aşağıdakılar mütləq istifadə olunmalıdır:

- [ ] C# OOP
- [ ] Interfaces
- [ ] LINQ
- [ ] Async/Await
- [ ] EF Core
- [ ] SQL Server
- [ ] Code First
- [ ] Migrations
- [ ] Relationships
- [ ] DTO
- [ ] Repository
- [ ] Service Layer
- [ ] Dependency Injection
- [ ] CRUD
- [ ] Filtering
- [ ] Sorting
- [ ] Pagination
- [ ] Order Business Logic
- [ ] Stock Management
- [ ] Transaction
- [ ] Exception Handling
- [ ] Soft Delete

---

# 🎯 Final Goal

Task tamamlandıqda sistem aşağıdakı axını dəstəkləməlidir:

```text
Customer
   ↓
Create Order
   ↓
Select Products
   ↓
Check Stock
   ↓
Calculate Total
   ↓
Create OrderItems
   ↓
Decrease Stock
   ↓
Save Transaction
   ↓
Order Created
```

Bu layihə tamamlandıqdan sonra **ASP.NET Core MVC** mərhələsinə keçə bilərsiniz.
