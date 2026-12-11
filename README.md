# HotelReservationsManager

A web application for managing hotel reservations, built with **ASP.NET Core MVC**, **Entity Framework Core** and **SQL Server**.

**Authors:** Atanas Georgiev and Daniel Dimov

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Database Design](#database-design)
- [Getting Started](#getting-started)
- [Code Examples](#code-examples)
- [Development Process and Team Roles](#development-process-and-team-roles)
- [Challenges](#challenges)
- [Future Improvements](#future-improvements)
- [Resources](#resources)

## Overview

HotelReservationsManager is a web-based system that brings the daily work of hotel booking into one place. It covers guests, rooms, reservations and user access, with a clear separation between presentation, business logic and data.

## Features

- **Client management:** keep and maintain guest records.
- **Room management:** manage rooms, their types, capacity, prices and availability.
- **Reservations:** create, process and cancel bookings.
- **Authentication and authorization:** sign-in with accounts created by an administrator, and role-based access (Administrator and User).
- **Visual overview:** dynamic display of free and occupied rooms, reservation lists and a shared navigation menu.

## Tech Stack

| Technology | Why we chose it |
| --- | --- |
| ASP.NET Core MVC | Cross-platform and modular, with built-in routing, middleware and security |
| Entity Framework Core | ORM that simplifies database access and schema migrations |
| SQL Server (LocalDB) | Reliable relational storage for local development |
| ASP.NET Core Identity | Ready-made sign-in, role management and security mechanisms |
| Razor View Engine | Dynamic pages mixing HTML and C#, with reusable partial views |
| Bootstrap | Styling and responsive layout |

## Architecture

The application is organized in three layers:

```mermaid
flowchart TD
    A["Presentation Layer<br/>Razor views"] <--> B["Business Logic Layer<br/>Controllers and services"]
    B <--> C["Data Access Layer<br/>Models and EF Core DbContext"]
    C <--> D[("SQL Server")]
```

- **Presentation:** Razor views for rooms, clients and reservations.
- **Business logic:** request handling, validation, booking and cancellation.
- **Data access:** EF Core models and the database context.

**Request flow example:** the user sends a request to `ReservationController.Create()`, the controller works with the data through `ApplicationDbContext`, and a Razor view renders the HTML response.

## Database Design

The database is managed with EF Core using the following models: `Room`, `Reservation`, `Client`, `User` and `ReservationClient`.

### Relationships

- **Reservations ↔ Clients:** many-to-many, through the `ReservationClient` join table.
- **Rooms → Reservations:** one-to-many.

### Rooms table

| Column | Type | Description |
| --- | --- | --- |
| `RoomNumber` | `int` | Unique room identifier |
| `Capacity` | `int` | Number of guests the room holds |
| `RoomType` | `enum` | Type of room |
| `IsAvailable` | `bool` | Whether the room is free |
| `AdultPrice` | `decimal` | Price per adult per night |
| `ChildPrice` | `decimal` | Price per child per night |
| `Reservations` | `ICollection<Reservation>` | Navigation property for the room's reservations |

## Getting Started

### Prerequisites

- .NET SDK (the version targeted by the project)
- SQL Server or SQL Server LocalDB
- Visual Studio, or the .NET CLI with the `dotnet-ef` tool

### Installation

1. Clone the repository and open the project folder.
2. Check the connection string in `appsettings.json`:

   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=HotelReservationsDb;Trusted_Connection=True;"
   }
   ```

3. Apply the database migrations:

   ```bash
   dotnet ef database update
   ```

4. Run the application:

   ```bash
   dotnet run
   ```

### Demo administrator account

| Email | Password |
| --- | --- |
| `admin@hotelreservations.com` | `Admin123!` |

## Code Examples

### Room management routes

| Operation | Route | Description |
| --- | --- | --- |
| Create | `/Rooms/Create` | Form for adding a new room |
| Read | `/Rooms/Index` | List of all rooms |
| Update | `/Rooms/Edit` | Form for editing a room |
| Delete | `/Rooms/Delete` | Confirmation and deletion |

### Role-based authorization

```csharp
[Authorize(Roles = "Admin")]
public IActionResult AdminPanel()
{
    return View();
}
```

### Model and database context

```csharp
public class Client
{
    [Key]
    public int ClientId { get; set; }

    [Required]
    [StringLength(50)]
    public string FirstName { get; set; }

    [Required]
    [StringLength(50)]
    public string LastName { get; set; }
}

public class ApplicationDbContext : DbContext
{
    public DbSet<Client> Clients { get; set; }
}
```

### Razor view (`Views/Clients/Index.cshtml`)

```cshtml
@model IEnumerable<HotelReservastionsManager.Models.Client>
@{
    ViewData["Title"] = "Index";
}
```

## Development Process and Team Roles

| Stage | Atanas Georgiev | Daniel Dimov |
| --- | --- | --- |
| Models and database | Models, EF Core setup and relationships | |
| Controllers | | Room, reservation, user and client controllers; booking logic |
| Views and UI | Room availability display, reservation lists, layout and navigation | Reservation create/edit, registration and login views |
| Authentication and authorization | Role-based action restrictions | ASP.NET Core Identity, login and role management |
| Testing and optimization | Testing, bug fixing, caching | Testing, bug fixing, caching |

    
