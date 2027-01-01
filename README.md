# DEPI project — application source

Team healthcare application built during DEPI training. This repository contains the ASP.NET Core backend and static HTML/CSS/JS frontend. It is not the full Smart Meds infrastructure or a claim of sole authorship.

## Structure

- `backend/DEPI-Project.sln`: .NET 8 solution.
- `backend/DEPI-Project`: Web API.
- `backend/DEPI.Core`: entities, DTOs and interfaces.
- `backend/DEPI.Infrastructure`: EF Core, SQL Server and migrations.
- `frontend`: static pages.

## Build

```bash
dotnet restore backend/DEPI-Project.sln
dotnet build backend/DEPI-Project.sln -c Release --no-restore
```

The CI build does not start the app, publish artifacts or access a database. There is no automated application test project in the solution yet.

## Running locally

Set `ConnectionStrings__DefaultConnection` to a dedicated local/test SQL Server database through the environment; the API applies migrations at startup. Never point an untested build at production. The existing publish profile and frontend deployment settings need review before any release.

Previously committed credentials must be rotated by the owner. Removing them from current files does not remove them from history.
