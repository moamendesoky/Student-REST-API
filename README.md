# Student REST API

An ASP.NET Core Web API for managing student records using a 3-layer architecture, ADO.NET, and SQL Server stored procedures.

## Technologies

- C# / .NET 8
- ASP.NET Core Web API
- ADO.NET (`Microsoft.Data.SqlClient`)
- Microsoft SQL Server (Stored Procedures)
- Swagger (`Swashbuckle.AspNetCore`)

## Architecture

The solution (`StudentApi.sln`) is organized into three layers:

- **API Layer (`MyFirstRestAPI_Porject`)**: Exposes REST endpoints via `StudentsController`, handles HTTP request validation and responses, and configures Swagger and application settings.
- **Business Layer (`StudentAPIBusinessLayer`)**: Contains the `Student` class and coordinates operations between the API and data access layers.
- **Data Access Layer (`StudentDataAccessLayer`)**: Contains `StudentDTO` and `StudentData`, which execute SQL Server stored procedures using ADO.NET.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/Students/All` | Get all students |
| `GET` | `/api/Students/Passed` | Get students who passed |
| `GET` | `/api/Students/AverageGrade` | Get the average student grade |
| `GET` | `/api/Students/{id}` | Get a student by ID |
| `POST` | `/api/Students` | Add a new student |
| `PUT` | `/api/Students/{id}` | Update an existing student |
| `DELETE` | `/api/Students/{id}` | Delete a student by ID |

## Database & ADO.NET

- Data access uses `Microsoft.Data.SqlClient` (`SqlConnection`, `SqlCommand`, `SqlDataReader`) with `CommandType.StoredProcedure`.
- `StudentData` calls the following stored procedures: `SP_GetAllStudents`, `SP_GetPassedStudents`, `SP_GetAverageGrade`, `SP_GetStudentById`, `SP_AddStudent`, `SP_UpdateStudent`, and `SP_DeleteStudent`.
- The SQL Server database and stored procedures must exist on your target instance before running database operations.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/moamendesoky/Student-REST-API.git
   cd Student-REST-API
   ```

2. Configure `ConnectionStrings:DefaultConnection` locally using one of these options:

   - **`MyFirstRestAPI_Porject/appsettings.Development.json` (gitignored):**
     ```json
     {
       "ConnectionStrings": {
         "DefaultConnection": "Server=YOUR_SERVER;Database=YOUR_DATABASE;Trusted_Connection=True;TrustServerCertificate=True;"
       }
     }
     ```
   - **Environment variable:**
     ```powershell
     $env:ConnectionStrings__DefaultConnection = "Server=YOUR_SERVER;Database=YOUR_DATABASE;Trusted_Connection=True;TrustServerCertificate=True;"
     ```

3. Restore packages and run the API:
   ```bash
   dotnet restore StudentApi.sln
   dotnet run --project MyFirstRestAPI_Porject/StudentApi.csproj
   ```

## Swagger

When running in the `Development` environment, Swagger UI is available at:

- `http://localhost:5215/swagger` (`http` profile)
- `https://localhost:7217/swagger` (`https` profile)
