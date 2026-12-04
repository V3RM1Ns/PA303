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

# TaskFlow – Tapşırıq İdarəetmə Sistemi

## 1. Layihənin məqsədi

TaskFlow istifadəçilərin layihələr yaratdığı, tapşırıqlar təyin etdiyi, iş prosesini izlədiyi və idarə etdiyi ASP.NET Core MVC əsaslı sistemdir.

Sistemin əsas məqsədi real şirkət layihələrində istifadə olunan Backend məntiqini praktiki şəkildə öyrənməkdir.

**Vacib:** Layihədə heç bir Database istifadə edilməməlidir.

Bütün məlumatlar `List<T>` vasitəsilə yaddaşda saxlanılmalıdır.

---

# 2. İstifadə olunacaq texnologiyalar

- C#
- ASP.NET Core MVC
- Dependency Injection
- LINQ
- Data Annotations
- DTO
- ViewModel
- Service Layer
- Interface
- In-Memory Storage

---

# 3. Layihənin arxitekturası

Aşağıdakı qovluq strukturunu yarat:

```text
TaskFlow/
│
├── Controllers/
│   ├── UserController.cs
│   ├── ProjectController.cs
│   └── TaskController.cs
│
├── Models/
│   ├── User.cs
│   ├── Project.cs
│   ├── TaskItem.cs
│   ├── Comment.cs
│   └── Category.cs
│
├── DTOs/
│   ├── User/
│   ├── Project/
│   └── Task/
│
├── ViewModels/
│
├── Services/
│   ├── Interfaces/
│   │   ├── IUserService.cs
│   │   ├── IProjectService.cs
│   │   └── ITaskService.cs
│   │
│   ├── UserService.cs
│   ├── ProjectService.cs
│   └── TaskService.cs
│
├── Storage/
│   └── InMemoryDatabase.cs
│
├── Views/
│
└── Program.cs
```

Bu strukturu ehtiyaca uyğun genişləndirə bilərsən.

---

# 4. Entity-lər

## 4.1 User (İstifadəçi)

Aşağıdakı property-ləri yarat:

- Id
- FirstName
- LastName
- Email
- Password
- Role
- CreatedAt
- IsActive

İstifadəçi rolları:

- Admin
- ProjectManager
- Developer

## 4.2 Project (Layihə)

Property-lər:

- Id
- Name
- Description
- StartDate
- EndDate
- ManagerId
- CreatedAt
- IsActive

## 4.3 TaskItem (Tapşırıq)

Property-lər:

- Id
- Title
- Description
- ProjectId
- AssignedUserId
- CategoryId
- Priority
- Status
- DueDate
- CreatedAt
- UpdatedAt
- IsActive

## 4.4 Category (Kateqoriya)

Property-lər:

- Id
- Name
- Description
- IsActive

## 4.5 Comment (Şərh)

Property-lər:

- Id
- Content
- TaskId
- UserId
- CreatedAt
- IsActive

---

# 5. Enum-lar

Aşağıdakı Enum-ları yarat.

### UserRole

- Admin
- ProjectManager
- Developer

### TaskStatus

- Todo
- InProgress
- InReview
- Completed
- Cancelled

### TaskPriority

- Low
- Medium
- High
- Critical

---

# 6. Funksional tələblər

## 6.1 İstifadəçi idarəetməsi

Aşağıdakı funksiyaları reallaşdır:

- Yeni istifadəçi yaratmaq.
- Bütün istifadəçiləri göstərmək.
- ID vasitəsilə istifadəçi tapmaq.
- İstifadəçi məlumatlarını yeniləmək.
- İstifadəçini deaktiv etmək.
- Ad, soyad və email vasitəsilə axtarış etmək.
- İstifadəçiləri rollarına görə filter etmək.
- Yalnız aktiv istifadəçiləri göstərmək.

### Validation qaydaları

- FirstName boş ola bilməz.
- LastName boş ola bilməz.
- Email düzgün formatda olmalıdır.
- Email unikal olmalıdır.
- Password minimum 8 simvoldan ibarət olmalıdır.

## 6.2 Layihə idarəetməsi

Aşağıdakı funksiyaları reallaşdır:

- Yeni layihə yaratmaq.
- Bütün layihələri göstərmək.
- ID ilə layihə tapmaq.
- Layihəni yeniləmək.
- Layihəni deaktiv etmək.
- Layihə adına görə axtarış etmək.
- ManagerId vasitəsilə filter etmək.
- Müəyyən ProjectManager-ə aid layihələri göstərmək.
- Layihəyə aid bütün tapşırıqları göstərmək.

### Business Logic qaydaları

- Layihənin adı boş ola bilməz.
- EndDate, StartDate-dən əvvəl ola bilməz.
- Manager mövcud və aktiv olmalıdır.
- Yalnız Admin və ProjectManager layihələri idarə edə bilər.
- Tamamlanmamış tapşırıqları olan layihə deaktiv edilə bilməz.

## 6.3 Tapşırıq idarəetməsi

Aşağıdakı funksiyaları reallaşdır:

- Yeni tapşırıq yaratmaq.
- Bütün tapşırıqları göstərmək.
- ID ilə tapşırıq tapmaq.
- Tapşırığı yeniləmək.
- Tapşırığı deaktiv etmək.
- Tapşırığı istifadəçiyə təyin etmək.
- Tapşırığın statusunu dəyişmək.
- Tapşırığın prioritetini dəyişmək.
- Müəyyən istifadəçiyə təyin olunmuş tapşırıqları göstərmək.
- Layihəyə aid tapşırıqları göstərmək.
- Vaxtı keçmiş tapşırıqları göstərmək.
- Tamamlanmış tapşırıqları göstərmək.
- Başlığa görə tapşırıq axtarmaq.

### Business Logic qaydaları

- Task Title boş ola bilməz.
- DueDate yaradılma tarixindən əvvəl ola bilməz.
- Project mövcud və aktiv olmalıdır.
- AssignedUser mövcud və aktiv olmalıdır.
- Cancelled statusunda olan tapşırıq Completed edilə bilməz.
- Completed tapşırıq yenidən InProgress edilə bilməz, əvvəlcə yenidən açılmalıdır.
- Yalnız Admin və ProjectManager tapşırıq təyin edə bilər.
- Developer yalnız özünə təyin edilmiş tapşırıqların statusunu dəyişə bilər.

## 6.4 Kateqoriya idarəetməsi

- Yeni kateqoriya yaratmaq.
- Bütün kateqoriyaları göstərmək.
- ID ilə kateqoriya tapmaq.
- Kateqoriyanı yeniləmək.
- Kateqoriyanı deaktiv etmək.
- Kateqoriya adına görə axtarış etmək.

### Qaydalar

- Kateqoriya adı unikal olmalıdır.
- Aktiv tapşırıqlarda istifadə olunan kateqoriya deaktiv edilə bilməz.

## 6.5 Şərh idarəetməsi

- Tapşırığa şərh əlavə etmək.
- Tapşırığın bütün şərhlərini göstərmək.
- Şərhi yeniləmək.
- Şərhi silmək.
- Müəyyən istifadəçinin yazdığı şərhləri göstərmək.

### Qaydalar

- Şərh boş ola bilməz.
- Şərhi yalnız müəllifi və ya Admin dəyişə və silə bilər.
- Şərh mövcud tapşırığa aid olmalıdır.

---

# 7. Axtarış, Filter, Sorting və Pagination

Tapşırıqlar üçün geniş axtarış və sıralama sistemi yarat.

## Filter

Tapşırıqları aşağıdakılara görə filter et:

- Status
- Priority
- AssignedUserId
- ProjectId
- CategoryId
- DueDate

## Sorting

Tapşırıqları aşağıdakılara görə sırala:

- CreatedAt
- DueDate
- Priority
- Title

Həm artan, həm də azalan sıralama dəstəklənməlidir.

## Search

Tapşırıqları Title və Description vasitəsilə axtarmaq mümkün olmalıdır.

## Pagination

Aşağıdakı məlumatları qaytar:

- PageNumber
- PageSize
- TotalCount
- TotalPages
- HasPreviousPage
- HasNextPage

Nümunə:

```text
GET /Task/Index?pageNumber=1&pageSize=10
```

---

# 8. Dashboard və statistika

Sistem üçün Dashboard funksionallığı yarat.

Dashboard aşağıdakı məlumatları göstərməlidir:

- Ümumi istifadəçi sayı.
- Ümumi layihə sayı.
- Ümumi tapşırıq sayı.
- Tamamlanmış tapşırıqlar.
- Gözləyən tapşırıqlar.
- Davam edən tapşırıqlar.
- Vaxtı keçmiş tapşırıqlar.
- Prioritetlərə görə tapşırıq sayı.
- Statuslara görə tapşırıq sayı.

Bu məlumatları View-ə ötürmək üçün DashboardViewModel yarat.

---

# 9. Arxitektura tələbləri

Aşağıdakı qaydalar məcburidir:

1. Controller daxilində Business Logic yazılmamalıdır.
2. Bütün Business Logic Service daxilində olmalıdır.
3. Hər Service üçün Interface yaradılmalıdır.
4. Dependency Injection istifadə edilməlidir.
5. Create və Update əməliyyatlarında DTO istifadə edilməlidir.
6. Lazım olan yerlərdə ViewModel istifadə edilməlidir.
7. Data Annotations ilə Validation tətbiq edilməlidir.
8. Controller daxilində ModelState.IsValid yoxlanılmalıdır.
9. Search, Filter və Sorting üçün LINQ istifadə edilməlidir.
10. Dəyişən və metod adları aydın olmalıdır.
11. Təkrarlanan kodlardan qaçılmalıdır.
12. Entity Framework və Database istifadə edilməməlidir.

---

# 10. In-Memory Storage

InMemoryDatabase adlı class yarat.

Bu class aşağıdakı List-ləri saxlamalıdır:

- List<User>
- List<Project>
- List<TaskItem>
- List<Category>
- List<Comment>

### Tələblər

- Layihə başladıqda nümunə məlumatlar əlavə edilməlidir.
- ID-lər unikal olmalıdır.
- ID-lər int tipində və ardıcıl artırılmalıdır.
- Bütün Service-lər eyni məlumat kolleksiyalarından istifadə etməlidir.
- Storage Dependency Injection vasitəsilə Singleton kimi qeydiyyatdan keçirilməlidir.
- Proqram yenidən başladıqda məlumatların itməsinə icazə verilir.

---

# 11. Əlavə çətinliklər (Bonus)

Əsas funksiyaları bitirdikdən sonra aşağıdakıları reallaşdır:

- NotFound üçün Custom Exception yarat.
- Mərkəzləşdirilmiş Exception Handling tətbiq et.
- Generic Pagination Response yarat.
- Təkrar istifadə edilə bilən Sorting mexanizmi qur.
- Custom Validation Attribute yarat.
- Task Activity History əlavə et.
- Tamamlanmamış tapşırıqları olan istifadəçinin deaktiv edilməsinin qarşısını al.
- Tamamlanmış tapşırıqlar əsasında Project Progress hesabla.
- Async Service metodları yarat.
- xUnit və Moq ilə Unit Test yaz.

---

# 12. Məhdudiyyətlər

- Database istifadə etmək olmaz.
- Entity Framework istifadə etmək olmaz.
- Repository Pattern məcburi deyil.
- Xarici API istifadə etmək olmaz.
- Authentication Framework məcburi deyil.
- Frontend Framework məcburi deyil.

Əsas diqqət Backend arxitekturasına və Business Logic-ə yönəldilməlidir.

---

# 13. Qiymətləndirmə

| Bölmə | Bal |
|---|---:|
| Entity dizaynı | 5 |
| User Management | 10 |
| Project Management | 15 |
| Task Management | 20 |
| Category və Comment Management | 10 |
| Filter, Sorting, Pagination | 10 |
| Dashboard | 5 |
| Service Architecture və DI | 10 |
| Validation və Business Logic | 10 |
| Kod keyfiyyəti | 5 |
| **Cəmi** | **100** |

---

# 14. Layihənin yekun məqsədi

Bu layihəni tamamladıqdan sonra aşağıdakı mövzuları praktiki şəkildə mənimsəmiş olmalısan:

- OOP
- MVC Architecture
- Dependency Injection
- SOLID Principles
- Service Layer
- DTO və ViewModel
- LINQ
- Business Logic
- Data Validation
- In-Memory Data Management

**Əsas məqsəd sürətli kod yazmaq deyil, təmiz, oxunaqlı və genişləndirilə bilən Backend sistemi qurmaqdır.**
