# FinWeb

**A full-stack financial research web app for searching companies, reviewing their financial statements, building a stock portfolio and sharing comments on stocks.**

FinWeb pairs a **React + TypeScript** frontend with an **ASP.NET Core 8 Web API**, a **SQL Server** database, and live market data from the **Financial Modeling Prep (FMP) API**.

---

## Features

### Company research
- **Company search:** search NASDAQ-listed companies by name or ticker
- **Company profile:** overview with key metrics (TTM) and financial ratios
- **Income statement:** historical revenue, expenses and earnings
- **Balance sheet:** assets, liabilities and equity
- **Cash flow statement:** operating, investing and financing cash flows
- Formatted large numbers and tables built for reading financial data

### Portfolio
- Add stocks to a personal portfolio from search results
- View and remove holdings
- Portfolio data is stored per user in the database

### Stock comments
- Post comments (title and content) on any stock
- View all comments for a stock, with filtering by symbol
- Edit and delete comments through the API

### Authentication and security
- User registration and login with **ASP.NET Core Identity**
- **JWT bearer tokens** for authenticated API requests
- Strong password rules (minimum 12 characters, with upper case, lower case, digit and symbol)
- Protected frontend routes. Search and company pages require login.

### Developer experience
- **Swagger UI** with JWT authorisation for testing the API in development
- Repository pattern and DTOs for clean separation between data, logic and controllers
- Entity Framework Core migrations for database schema management
- Built-in design guide page (`/design-guide`) for UI components

---

## Tech Stack

| Layer            | Technology                                                                 |
| ---------------- | -------------------------------------------------------------------------- |
| Frontend         | React 19, TypeScript, React Router 7, Tailwind CSS                         |
| Forms and validation | React Hook Form, Yup                                                   |
| HTTP and UI utilities | Axios, React Toastify, React Spinners, React Icons                    |
| Backend          | ASP.NET Core 8 Web API (C#)                                                |
| Auth             | ASP.NET Core Identity, JWT Bearer authentication                           |
| ORM and database | Entity Framework Core 8, Microsoft SQL Server                              |
| API docs         | Swagger / Swashbuckle                                                      |
| Market data      | [Financial Modeling Prep API](https://site.financialmodelingprep.com/developer/docs) |

---

## Architecture

```
┌──────────────────────┐        ┌──────────────────────────┐        ┌──────────────┐
│  React frontend      │  JWT   │  ASP.NET Core 8 Web API  │  EF    │  SQL Server  │
│  (TypeScript)        │ ─────► │  Controllers → Repos     │ ─────► │  FinWebDB    │
│                      │        │                          │        └──────────────┘
│  Company data ───────┼──┐     │  FMPService ─────────────┼──┐
└──────────────────────┘  │     └──────────────────────────┘  │
                          ▼                                   ▼
                 ┌─────────────────────────────────────────────────┐
                 │         Financial Modeling Prep API             │
                 └─────────────────────────────────────────────────┘
```

- The **frontend** calls FMP directly for search, profiles and financial statements, and calls the FinWeb API for auth, portfolio and comments.
- The **API** uses FMP to look up and save a stock when a user adds it to their portfolio or comments on a stock that isn't in the database yet.

---

## Project Structure

```
finweb/
├── FinWeb.sln
├── api/                          # ASP.NET Core 8 Web API
│   ├── Controllers/              # Account, Stock, Comment, Portfolio endpoints
│   ├── Data/                     # ApplicationDBContext (EF Core + Identity)
│   ├── Dtos/                     # Request / response models
│   ├── Extensions/               # Claims helpers
│   ├── Helpers/                  # Query objects for filtering, sorting and paging
│   ├── Interfaces/               # Repository and service contracts
│   ├── Migrations/               # EF Core migrations
│   ├── Models/                   # AppUser, Stock, Comment, Portfolio
│   ├── Repository/               # Data-access implementations
│   ├── Service/                  # TokenService (JWT), FMPService (market data)
│   ├── Program.cs
│   └── appsettings.json
└── frontend/                     # React + TypeScript client
    ├── public/
    └── src/
        ├── Components/           # Navbar, Search, CardList, BalanceSheet, IncomeStatement, ...
        ├── Context/              # UseAuth (auth state and token handling)
        ├── Helpers/              # Number formatting, error handling
        ├── Models/               # Frontend data models
        ├── Pages/                # Home, Login, Register, Search, Company, DesignGuide
        ├── Routes/               # Router and ProtectedRoute
        ├── Services/             # Auth, Portfolio, Comment API clients
        ├── api.tsx               # FMP API calls
        └── company.d.ts          # Financial data type definitions
```

---

## API Endpoints

Base URL (development): `http://localhost:5226`

| Method | Endpoint                     | Description                          | Auth |
| ------ | ---------------------------- | ------------------------------------ | ---- |
| POST   | `/api/account/register`      | Register a new user                  | No   |
| POST   | `/api/account/login`         | Log in and receive a JWT             | No   |
| GET    | `/api/stock`                 | List stocks (supports query filters) | Yes  |
| GET    | `/api/stock/{id}`            | Get a stock by ID                    | Yes  |
| POST   | `/api/stock`                 | Create a stock                       | Yes  |
| PUT    | `/api/stock/{id}`            | Update a stock                       | Yes  |
| DELETE | `/api/stock/{id}`            | Delete a stock                       | Yes  |
| GET    | `/api/comment`               | List comments (filter by symbol)     | Yes  |
| GET    | `/api/comment/{id}`          | Get a comment by ID                  | Yes  |
| POST   | `/api/comment/{symbol}`      | Add a comment to a stock             | Yes  |
| PUT    | `/api/comment/{id}`          | Update a comment                     | Yes  |
| DELETE | `/api/comment/{id}`          | Delete a comment                     | Yes  |
| GET    | `/api/portfolio`             | Get the logged-in user's portfolio   | Yes  |
| POST   | `/api/portfolio?symbol=`     | Add a stock to the portfolio         | Yes  |
| DELETE | `/api/portfolio?symbol=`     | Remove a stock from the portfolio    | Yes  |

When the API runs in development, you can explore and test every endpoint at **`/swagger`**.

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) 18+ and npm
- Microsoft SQL Server (Express or LocalDB works)
- EF Core CLI: `dotnet tool install --global dotnet-ef`
- A free API key from [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs)

### 1. Clone the repository

```bash
git clone https://github.com/temiaderinwale/finweb.git
cd finweb
```

### 2. Configure and run the API

Store your settings with .NET user secrets so they never end up in the repository:

```bash
cd api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=FinWebDB;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets set "FMPKey" "<your-fmp-api-key>"
dotnet user-secrets set "JWT:Issuer" "http://localhost:5226"
dotnet user-secrets set "JWT:Audience" "http://localhost:5226"
dotnet user-secrets set "JWT:SigningKey" "<a-long-random-secret-at-least-64-characters>"
```

Create the database and start the API:

```bash
dotnet ef database update
dotnet run
```

The API runs at `http://localhost:5226`, and Swagger is available at `http://localhost:5226/swagger`.

### 3. Configure and run the frontend

```bash
cd ../frontend
npm install
```

Create a `.env` file in `frontend/`:

```env
REACT_APP_API_KEY=<your-fmp-api-key>
```

Start the development server:

```bash
npm start
```

The app opens at `http://localhost:3000`.

---

## Usage

1. **Register** a new account, or **log in**.
2. **Search** for a company by name or ticker (for example, `AAPL`).
3. Open a company to see its **profile, income statement, balance sheet and cash flow**.
4. **Add** companies to your **portfolio** from the search results, and remove them when you no longer want them.
5. Leave **comments** on a stock and read what others have posted.

---

## Roadmap

- [ ] Charts for financial statement trends
- [ ] Portfolio performance tracking (value, gains and losses)
- [ ] Stock comparison view
- [ ] Deployment (API on Azure, frontend on Netlify or Vercel)
- [ ] Unit and integration tests

---

## Author

**Temitope Dennis Aderinwale**
Software Engineer · Automation Engineer · AI Trainer
Lagos, Nigeria
GitHub: [@temiaderinwale](https://github.com/temiaderinwale)
