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

