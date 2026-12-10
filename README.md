<p align="right"><a href="README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle"><img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico" alt="Türkçe"></a></p>

<p align="center"><img src=".github/assets/logo.svg" alt="Spring JPA API Example logo" width="160"></p>

<h1 align="center">Spring JPA API Example</h1>

<p align="center">A small Customer CRUD API built with Spring Boot, Spring Data JPA, SQLite and Swagger.</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#api">API</a> ·
  <a href="#project-structure">Project structure</a>
</p>

This project was written as the final exam of the Java 401 course given by Serkan İŞLEYEN. It shows a layered Spring Boot API around a single `Customer` entity, with request and response DTOs and interactive documentation in Swagger UI.

## Features

- Create, read, update and delete customers over a REST API.
- Spring Data JPA with a file-based SQLite database. No database server is needed.
- Separate create, update and response DTOs, mapped with ModelMapper.
- Swagger UI for documentation and testing, linked from a landing page at `/`.
- One entity example: `Customer` with first name, last name, telephone number and birth date.

## Requirements

| Tool | Version |
|---|---|
| Java | 11 or newer |
| Maven | Included as the Maven Wrapper (`mvnw`) |

Main libraries: Spring Boot 2.7.7 (Web, Data JPA, DevTools), SQLite JDBC 3.40.0.0, Springfox 3.0.0, ModelMapper 3.1.1, Lombok.

## Getting started

Clone the repository and start the app with the Maven Wrapper:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

Then open:

- `http://localhost:8080/` for the landing page
- `http://localhost:8080/swagger-ui/` for Swagger UI

Build a runnable jar:

```bash
./mvnw package
java -jar target/example-0.0.1-SNAPSHOT.jar
```

The database is a SQLite file named `app.db` in the working directory. The schema is created on startup and dropped on shutdown (`spring.jpa.hibernate.ddl-auto=create-drop`), so data does not persist between runs. Settings live in `src/main/resources/application.properties`.

There are no tests yet.

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/customers` | Create a customer |
| `PUT` | `/customers` | Update a customer (the `id` goes in the body) |
| `GET` | `/customers/{id}` | Get one customer |
| `GET` | `/customers/` | List all customers |
| `DELETE` | `/customers/{id}` | Delete a customer |

Example request body for `POST /customers`:

```json
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "telephoneNumber": "5550000000",
  "birthDate": "1990-01-01"
}
```

## Project structure

The code follows a layered MVC layout under `src/main/java/com/enesthedev/example`:

```
config/         ModelMapper, Swagger and landing page configuration
controllers/    CustomerController
dto/Customer/   CustomerCreateDto, CustomerUpdateDto, CustomerDto
entities/       Customer
repositories/   CustomerRepository
services/       CustomerService and CustomerServiceImpl
utils/          MapperUtil
```

The landing page is `src/main/resources/static/index.html`.
