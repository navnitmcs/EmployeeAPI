# EmployeeAPI - ASP.NET Core Web API with CI/CD

A simple **ASP.NET Core 8 Web API** application with **GitHub Actions CI pipeline**.

This project demonstrates:

- ASP.NET Core Web API
- REST API CRUD operations
- Swagger API Documentation
- GitHub Actions CI Pipeline
- Automated Build and Test

---

# Technologies Used

- ASP.NET Core 8
- C#
- Swagger / OpenAPI
- GitHub Actions
- .NET SDK 8

---

# Project Structure

```
EmployeeAPI
│
├── Controllers
│   └── EmployeesController.cs
│
├── Models
│   └── Employee.cs
│
├── Program.cs
├── EmployeeAPI.csproj
│
├── .github
│   └── workflows
│       └── dotnet-ci.yml
│
└── README.md
```

---

# Prerequisites

Install:

- .NET 8 SDK

Check installation:

```bash
dotnet --version
```

Example:

```
8.0.423
```

---

# Run Application Locally

Clone repository:

```bash
git clone https://github.com/yourusername/EmployeeAPI.git
```

Go inside project:

```bash
cd EmployeeAPI
```

Restore packages:

```bash
dotnet restore
```

Build project:

```bash
dotnet build
```

Run application:

```bash
dotnet run
```

Application will start:

```
http://localhost:5000
```

---

# Swagger API Documentation

Open browser:

```
http://localhost:5000/swagger
```

Swagger provides a UI to test all API endpoints.

---

# API Endpoints

## Get All Employees

```
GET /api/employees
```

Example response:

```json
[
  {
    "id":1,
    "name":"John",
    "department":"IT",
    "salary":50000
  }
]
```

---

## Get Employee By Id

```
GET /api/employees/{id}
```

Example:

```
GET /api/employees/1
```

---

## Create Employee

```
POST /api/employees
```

Request:

```json
{
  "id":3,
  "name":"David",
  "department":"Finance",
  "salary":60000
}
```

---

## Update Employee

```
PUT /api/employees/{id}
```

Example:

```
PUT /api/employees/3
```

---

## Delete Employee

```
DELETE /api/employees/{id}
```

Example:

```
DELETE /api/employees/3
```

---

# GitHub Actions CI Pipeline

Pipeline file:

```
.github/workflows/dotnet-ci.yml
```

The pipeline automatically runs when code is pushed to the main branch.

Pipeline steps:

```
Git Push
    |
    |
GitHub Actions
    |
    |
Restore Packages
    |
    |
Build Application
    |
    |
Run Tests
    |
    |
Publish Application
```

---

# CI Workflow

Example:

```yaml
name: ASP.NET Core CI

on:
  push:
    branches:
      - main

jobs:
  build:

    runs-on: ubuntu-latest

    steps:

    - uses: actions/checkout@v4

    - name: Setup .NET
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: 8.0.x

    - name: Restore
      run: dotnet restore

    - name: Build
      run: dotnet build --configuration Release

    - name: Test
      run: dotnet test --configuration Release
```

---

# Git Commands

Initialize repository:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial commit"
```

Add GitHub repository:

```bash
git remote add origin https://github.com/yourusername/EmployeeAPI.git
```

Push code:

```bash
git push -u origin main
```

---

# CI Pipeline Result

After every push:

GitHub Actions will:

✅ Download source code  
✅ Install .NET SDK  
✅ Restore dependencies  
✅ Build project  
✅ Run tests  
✅ Generate publish output  

---

# Future Improvements

Possible enhancements:

- Add SQL Server Database
- Add Entity Framework Core
- Add Authentication (JWT)
- Add Unit Tests
- Add Docker Support
- Add CD deployment to Azure App Service

---

# Author

EmployeeAPI Demo Project

ASP.NET Core + GitHub Actions CI/CD

## CI/CD Status

GitHub Actions is configured for this project.
