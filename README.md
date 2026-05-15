# 🦈 Shark — Financial REST API

A RESTful financial API built with **ASP.NET Core 8** that allows users to manage a stock portfolio, browse stocks, and leave comments. It integrates with the **Financial Modeling Prep (FMP)** API for real-time stock data and uses **JWT authentication** for secure access.

---

## 🚀 Features

- User registration and login with JWT authentication
- Browse and search stocks with real-time data from FMP
- Manage a personal stock portfolio (add/remove stocks)
- Comment on stocks
- Secure endpoints with ASP.NET Core Identity
- Swagger UI for API exploration and testing

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core 8 |
| Language | C# |
| ORM | Entity Framework Core 8 |
| Database | SQL Server |
| Auth | ASP.NET Core Identity + JWT |
| External API | Financial Modeling Prep (FMP) |
| Serialization | Newtonsoft.Json |
| Docs | Swagger / OpenAPI |
| Containerization | Docker |

---

## 📁 Project Structure

```
shark/
├── Controllers/       # API endpoints
├── Models/            # Domain entities
├── Dtos/              # Data transfer objects
├── Mappers/           # Entity <-> DTO mappings
├── Interfaces/        # Repository and service contracts
├── Repository/        # Data access layer
├── Service/           # Business logic (Token, FMP)
├── Data/              # DbContext and DB config
├── Extensions/        # App/service extension methods
├── Helpers/           # Query filters and utilities
├── Migrations/        # EF Core migrations
└── Program.cs         # App entry point
```

---

## ⚙️ Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Docker](https://www.docker.com/) (optional)
- FMP API key from [financialmodelingprep.com](https://financialmodelingprep.com)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/AhmedHamdi0/shark.git
   cd shark
   ```

2. **Configure `appsettings.json`**
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Your SQL Server connection string"
     },
     "JWT": {
       "Issuer": "your-issuer",
       "Audience": "your-audience",
       "SigningKey": "your-secret-key"
     },
     "FMPKey": "your-fmp-api-key"
   }
   ```

3. **Apply migrations**
   ```bash
   dotnet ef database update
   ```

4. **Run the application**
   ```bash
   dotnet run
   ```

5. **Open Swagger UI**
   ```
   https://localhost:{port}/swagger
   ```

### Docker

```bash
docker build -t shark-api .
docker run -p 8080:80 shark-api
```

---

## 🔐 Authentication

All protected routes require a Bearer token in the `Authorization` header:

```
Authorization: Bearer <your_token>
```

Obtain a token by calling the `/api/account/login` endpoint.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
