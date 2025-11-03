# CollegeEventManagement

This is a ready-to-run **ASP.NET Core 8 MVC** project for a *College Event Management System*.

## Features
- ASP.NET Core Identity for authentication (register/login)
- SQLite database (file-based) via EF Core
- Events CRUD (authenticated users can create/edit/delete events)
- Event registration for authenticated users
- Bootstrap 5 UI (via CDN)

## Quick run (on machine with .NET 8 SDK):
1. Extract the archive.
2. Open terminal inside the project folder.
3. Run: `dotnet restore`
4. Add EF tools if you don't have them: `dotnet tool install --global dotnet-ef` (optional)
5. Create initial migration and update database:
   - `dotnet ef migrations add InitialCreate`
   - `dotnet ef database update`
6. Run the app: `dotnet run`
7. Open `https://localhost:5001` (or URL printed in terminal).

> No seeded accounts are included. Register a new account via **/Identity/Account/Register**.
