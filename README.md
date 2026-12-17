# 🛒 E-Commerce API

A scalable and modular E-Commerce RESTful API built with **ASP.NET Core 8**, following a layered architecture to promote separation of concerns, maintainability, and extensibility.

The project provides a backend foundation for an e-commerce platform, integrating database persistence, authentication infrastructure, caching capabilities, and payment processing.

## 🚀 Tech Stack

| Technology | Purpose |
|---|---|
| C# | Backend programming language |
| ASP.NET Core 8 Web API | RESTful API development |
| Entity Framework Core 8 | ORM and database operations |
| SQL Server | Relational database |
| ASP.NET Core Identity | Identity management |
| JWT Bearer Authentication | Token-based authentication |
| Redis | Caching infrastructure |
| AutoMapper | Object-to-object mapping |
| Stripe | Payment integration |
| Swagger / OpenAPI | API documentation and testing |

## 🏗️ Architecture

The solution is organized into separate layers to ensure clean responsibilities and maintainable code.

```text
E-Commerce/
│
├── E-Commerce.API/
│   ├── Controllers/
│   ├── Program.cs
│   └── appsettings.json
│
├── Core/
│   ├── Domain/
│   ├── Services/
│   └── Services.Abstractions/
│
├── Infrastructure/
│   ├── Persistence/
│   └── Presentation/
│
├── Shared/
│
└── E-Commerce.sln
```

### Layer Responsibilities

- **API Layer:** Application entry point, HTTP pipeline, and API endpoints.
- **Domain Layer:** Core business entities and domain-related models.
- **Services Layer:** Business logic and application services.
- **Services.Abstractions:** Service contracts and interfaces.
- **Persistence Layer:** Database access and infrastructure integrations.
- **Presentation Layer:** Presentation-related services and configurations.
- **Shared Layer:** Common components and reusable utilities.

## ✨ Key Integrations

- **Authentication:** ASP.NET Core Identity and JWT Bearer authentication infrastructure.
- **Database Management:** SQL Server integration using Entity Framework Core.
- **Caching:** Redis integration.
- **Payment Processing:** Stripe integration.
- **Object Mapping:** AutoMapper.
- **API Documentation:** Swagger / OpenAPI.
- **Error Handling:** Custom exception-handling middleware.
- **Database Initialization:** Database seeding during application startup.

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Redis](https://redis.io/)
- Visual Studio 2022 or a compatible IDE

### 1. Clone the Repository

```bash
git clone https://github.com/mohamed-mostafa-ragab/E-Commerce.git
```

### 2. Navigate to the Project

```bash
cd E-Commerce
```

### 3. Configure Application Settings

Update your database connection strings and integration settings in `appsettings.json` or through a secure configuration provider.

Required configuration includes:

- SQL Server connection strings.
- Redis connection string.
- JWT authentication settings.
- Stripe API credentials.
- Application base URL.

**Security Note:** Never commit real credentials, API keys, or JWT secrets to source control.

### 4. Restore Dependencies

```bash
dotnet restore
```

### 5. Build the Solution

```bash
dotnet build
```

### 6. Run the API

```bash
dotnet run --project E-Commerce.API
```

### 7. Explore API Documentation

When running in the Development environment, Swagger UI is enabled for exploring and testing the available API endpoints.

## 🔐 Configuration & Security

For a production-ready deployment:

- Store secrets using environment variables or .NET User Secrets.
- Use a strong JWT signing key.
- Keep Stripe credentials private.
- Configure database credentials securely.
- Enable HTTPS.
- Restrict CORS to trusted origins.

## 👨‍💻 Author

**Mohamed Mostafa Ragab**

- GitHub: [@mohamed-mostafa-ragab](https://github.com/mohamed-mostafa-ragab)
- Project Repository: [E-Commerce API](https://github.com/mohamed-mostafa-ragab/E-Commerce)

---

<p align="center">
  Built with ❤️ using ASP.NET Core 8
</p>
