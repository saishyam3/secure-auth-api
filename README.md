# 🔐 Secure Auth API

A production-ready authentication and authorisation system built with **ASP.NET Core 9**, **PostgreSQL**, and **React TypeScript**.

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_9-512BD4?logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

---

## 📋 Overview

This project implements a **full authentication and authorisation system** following industry best practices. It covers secure token management, role-based access control, and a modern React frontend — all fully tested and documented.

---

## ✨ Features

- ✅ **JWT Authentication** — Secure token-based login
- ✅ **Refresh Token Rotation** — Prevents token theft and replay attacks
- ✅ **Role-Based Access Control (RBAC)** — Admin / User role separation
- ✅ **Entity Framework Core Migrations** — Database versioning and schema management
- ✅ **Swagger / OpenAPI Documentation** — Interactive API explorer
- ✅ **Axios Interceptors** — Automatic token refresh on the frontend
- ✅ **Unit & Integration Tests** — Reliable and maintainable codebase

---

## 🏗️ Architecture

```
┌─────────────────────────┐        ┌──────────────────────────┐
│   React TypeScript      │ ──────▶│   ASP.NET Core 9 API     │
│   (Frontend)            │ ◀────── │   (Backend)              │
│                         │        │                          │
│  - Axios interceptors   │        │  - JWT + Refresh Tokens  │
│  - Protected routes     │        │  - RBAC Middleware        │
│  - Auth context         │        │  - EF Core + PostgreSQL  │
└─────────────────────────┘        └──────────────────────────┘
                                              │
                                   ┌──────────▼───────────┐
                                   │     PostgreSQL DB     │
                                   │  - Users & Roles      │
                                   │  - Refresh Tokens     │
                                   └──────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | ASP.NET Core 9, C# |
| Auth | JWT, Refresh Token Rotation |
| Database | PostgreSQL, Entity Framework Core |
| Frontend | React 18, TypeScript, Axios |
| Docs | Swagger / OpenAPI |
| Testing | xUnit, Integration Tests |

---

## 🚀 Getting Started

### Prerequisites
- .NET 9 SDK
- PostgreSQL 15+
- Node.js 18+

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/saishyam3/secure-auth-api.git
cd secure-auth-api

# Update connection string in appsettings.json
# "ConnectionStrings": { "Default": "Host=localhost;Database=authdb;Username=postgres;Password=yourpassword" }

# Run database migrations
dotnet ef database update

# Start the API
dotnet run
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

### API Documentation
Once running, open: `http://localhost:5000/swagger`

---

## 📡 API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|:---:|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | Login and get tokens | ❌ |
| POST | `/api/auth/refresh` | Refresh access token | ❌ |
| POST | `/api/auth/logout` | Revoke refresh token | ✅ |
| GET | `/api/users/me` | Get current user profile | ✅ |
| GET | `/api/admin/users` | List all users (Admin only) | ✅ Admin |

---

## 🔒 Security Design

- Access tokens expire in **15 minutes**
- Refresh tokens expire in **7 days** and are rotated on every use
- Old refresh tokens are **invalidated immediately** after rotation
- Passwords hashed with **BCrypt**
- Role claims embedded in JWT payload

---

## 🧪 Running Tests

```bash
dotnet test
```

---

## 📄 License

MIT License — feel free to use and adapt.

---

## 👤 Author

**Sai Syamsunder Reddy Nallamilli**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sai--syam-blue?logo=linkedin)](https://linkedin.com/in/sai-syam)
[![GitHub](https://img.shields.io/badge/GitHub-saishyam3-black?logo=github)](https://github.com/saishyam3)
