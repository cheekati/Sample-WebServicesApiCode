# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a **Contoso Pizza REST API** — an ASP.NET Core 6.0 Web API sample project. The source code lives in `ContosoPizza_extracted/ContosoPizza/`.

### Prerequisites

- .NET 6.0 SDK installed at `/usr/local/dotnet`
- PATH and DOTNET_ROOT are configured in `~/.bashrc`

### Running the Application

```bash
cd /workspace/ContosoPizza_extracted/ContosoPizza
dotnet run --urls "http://localhost:5041"
```

The API will be available at `http://localhost:5041` with Swagger UI at `http://localhost:5041/swagger`.

### Key Endpoints

- `GET /WeatherForecast` — Returns random weather forecast data
- Swagger docs: `GET /swagger/v1/swagger.json`
- Swagger UI: `http://localhost:5041/swagger/index.html`

### Build & Test

```bash
cd /workspace/ContosoPizza_extracted/ContosoPizza
dotnet restore
dotnet build
```

There are no automated tests in this project. Validate changes by building (`dotnet build`) and running the app to test endpoints via curl or Swagger UI.

### Notes

- This is a tutorial/sample project. The `PizzaService` (in-memory CRUD) exists but has no controller wired up by default — that is intended for the learner to implement.
- No database or external services are required; data is stored in-memory.
- The project targets `net6.0` which is end-of-life but still works with the installed SDK (6.0.428).
- HTTPS redirection is enabled by default but for local dev testing, use the HTTP URL (`http://localhost:5041`).
