# Secure Auth API

A production-grade authentication system built with ASP.NET Core 9 Web API and React TypeScript.

## Features
- JWT access token authentication (HS256)
- Refresh token rotation with revocation
- Role-based authorization (Admin / User)
- Secure password hashing with BCrypt
- PostgreSQL database with Entity Framework Core
- Swagger UI for API documentation and testing

## Tech Stack
- Backend: ASP.NET Core 9, Entity Framework Core 9, PostgreSQL
- Authentication: JWT Bearer, BCrypt.Net
- Documentation: Swagger / OpenAPI
- Frontend: React TypeScript (in progress)

## API Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/auth/register | Register new user | No |
| POST | /api/auth/login | Login and get tokens | No |
| POST | /api/auth/refresh | Refresh access token | No |
| POST | /api/auth/logout | Revoke refresh token | No |
| GET | /api/user/me | Get current user | Yes |
| GET | /api/user/all | Get all users | Admin only |

## Setup
1. Clone the repository
2. Update appsettings.json with your PostgreSQL connection
3. Run migrations: `Update-Database`
4. Run: `dotnet run`
5. Open Swagger: `http://localhost:5073/swagger`