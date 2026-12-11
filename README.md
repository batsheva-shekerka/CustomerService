# Customer Service Call Analysis System

A platform that scores the quality of Hebrew customer-service calls. It watches each company’s audio folder, transcribes recordings with Azure Speech, separates the agent from the customer, and scores tone, volume, speech rate, and how the customer’s sentiment changes during the call.

The React client lives in a separate repo: [CustomerService-client](https://github.com/batsheva-shekerka/CustomerService-client).

## Features

- Ingests `.wav` recordings from a company audio folder (one subfolder per operator, named by email)
- Transcribes Hebrew calls with **Azure Speech** (conversation transcription / speaker IDs)
- Splits agent and customer audio with **NAudio** and measures volume
- Analyzes sentiment with **Azure Text Analytics** (agent tone, customer start vs end of call)
- Saves a per-call score: operator tone, conflict resolution, professionalism, overall score, and improvement notes
- JWT authentication with roles: `Operator`, `Admin`, `SystemManager`
- Passwords hashed with **BCrypt**
- Background worker that scans folders daily at 02:00 and moves processed files into `Processed`

## Tech stack

| Layer | Technologies |
| --- | --- |
| API | C#, ASP.NET Core 8, Swagger |
| Data | SQL Server, Entity Framework Core |
| Auth | JWT Bearer, BCrypt |
| Analysis | Azure Speech, Azure Text Analytics, NAudio |
| Client | React, Redux Toolkit, MUI ([separate repo](https://github.com/batsheva-shekerka/CustomerService-client)) |

## Architecture

```
CustomerService.webApi   HTTP API, JWT, CORS, Swagger
Service                  Business logic, call analysis, folder watcher
Repository               Entities and data access
DataContext              EF Core DbContext and migrations
Common                   DTOs shared by API and services
```

Flow for each recording:

1. `FolderWatcherWorker` finds `.wav` files under `{company.AudioFolderRoute}/{operatorEmail}/`
2. `CallAnalysisService` transcribes the file and identifies the agent (using the company’s intro phrase when possible)
3. Agent and customer tracks are split; volume and words-per-second are measured
4. Sentiment is scored for the agent and for the start/end of the customer side
5. A `Call` and `Score` are stored in SQL Server
6. The file is moved to a `Processed` folder

## Prerequisites

- .NET 8 SDK
- SQL Server (LocalDB or Express is enough for local use)
- Azure Speech key (region used in code: `westeurope`)
- Azure Language / Text Analytics endpoint and key

## Configuration

`appsettings.json` is gitignored. Create `CustomerService.webApi/appsettings.json` (and `appsettings.Development.json` if you want) with:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Jwt": {
    "Key": "a-secret-at-least-32-characters-long",
    "Issuer": "https://localhost:7124/",
    "Audience": "https://localhost:7124/"
  },
  "ConnectionStrings": {
    "database": "Server=localhost\\SQLEXPRESS;Database=Customer_Service;Trusted_Connection=True;TrustServerCertificate=True"
  },
  "AzureServices": {
    "TextAnalyticsEndpoint": "https://YOUR-RESOURCE.cognitiveservices.azure.com/",
    "TextAnalyticsKey": "YOUR_TEXT_ANALYTICS_KEY",
    "SpeechKey": "YOUR_SPEECH_KEY"
  }
}
```

CORS allows the Vite client at `http://localhost:5173`.

## Run the API

```bash
dotnet restore
dotnet ef database update --project DataContext --startup-project CustomerService.webApi
dotnet run --project CustomerService.webApi
```

- HTTP: `http://localhost:5073`
- HTTPS: `https://localhost:7124`
- Swagger (Development): `https://localhost:7124/swagger`

Login:

```http
POST /login
Content-Type: application/json

{ "email": "user@example.com", "password": "..." }
```

The response includes a JWT. Send it as `Authorization: Bearer <token>`.

## Audio folders

Each company has an `AudioFolderRoute`. Under that path, create one folder per operator, named with the operator’s email, and drop `.wav` files there:

```
C:\Calls\Acme\
  agent@acme.com\
    call-001.wav
    Processed\
```

The worker looks up the operator by that folder name, runs analysis, then moves the file into `Processed`.

## Main API routes

All of these except `/login` sit under `api/` and require a JWT.

| Method | Route | Roles |
| --- | --- | --- |
| POST | `/login` | public |
| GET/POST/PUT/DELETE | `api/Company` | Admin / SystemManager (create: SystemManager) |
| GET/POST/PUT/DELETE | `api/Operator` | Admin / SystemManager (some GET/PUT also Operator) |
| GET/POST/PUT/DELETE | `api/Call` | Admin / SystemManager |
| GET | `api/Call/operator/{id}` | Admin, SystemManager, Operator |
| GET | `api/Call/GetDailyImprovement/{id}` | Admin, SystemManager |
| GET/POST/PUT/DELETE | `api/Score` | varies by action |

## Client

```bash
git clone https://github.com/batsheva-shekerka/CustomerService-client.git
cd CustomerService-client
npm install
npm run dev
```

The UI runs on `http://localhost:5173` and talks to this API.
