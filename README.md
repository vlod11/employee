# Employees

An employee application with an Angular frontend, an ASP.NET Core API and MongoDB. The code includes employee and position models, API endpoints, and UI components for listing and adding records.

## Stack and structure

- [`Client/`](Client): Angular 8 frontend.
- [`WebApi/Web/`](WebApi/Web): ASP.NET Core 3.1 API, with Swagger.
- [`WebApi/`](WebApi): services, models and MongoDB repositories.

## Run locally

The original setup uses .NET Core SDK 3.1, Node.js 12.14.0 and MongoDB. Start MongoDB on its default port, 27017, and create an `EmployeesDb` database. Open [`WebApi/employeesApp.sln`](WebApi/employeesApp.sln) in Visual Studio or Rider and run the web project. Its launch profile uses `http://localhost:5000`; Swagger is at `http://localhost:5000/swagger/index.html`.

In a second terminal, start the frontend:

```sh
cd Client
npm install
npm start
```

Then visit `http://localhost:4200/`. These instructions come from the original project setup and launch profile. This older stack and its setup have not been retested recently.
