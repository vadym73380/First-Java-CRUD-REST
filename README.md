# First-Java-CRUD-REST

Spring Boot CRUD application that manages **customers** and exposes them through a REST API (JSON).

**Student ID:** 73380
**Course:** Team Project – IT, Vistula University

## Tech stack

- Java 17+, Spring Boot 3.3 (Web, Data JPA, Validation)
- H2 in-memory database (3 sample customers are loaded on startup from `data.sql`)
- Maven

## Running the application

Requirements: JDK 17 or newer, Maven 3.9+ (or IntelliJ IDEA, which has Maven built in).

```bash
git clone https://github.com/vadym73380/First-Java-CRUD-REST.git
cd First-Java-CRUD-REST
mvn spring-boot:run
```

In IntelliJ IDEA: open the project folder → run `CrudApplication`.

The API is available at `http://localhost:8081`.
H2 console: `http://localhost:8081/h2-console` (JDBC URL `jdbc:h2:mem:customersdb`, user `sa`, empty password).

Run the automated tests:

```bash
mvn test
```

> Data is stored in memory, so it resets to the sample data on every restart.

## Project structure

```
src/main/java/pl/vistula/crud/
├── CrudApplication.java            – entry point
├── customer/
│   ├── Customer.java               – JPA entity + validation rules
│   ├── CustomerRepository.java     – Spring Data JPA repository
│   ├── CustomerService.java        – business logic
│   ├── CustomerController.java     – REST endpoints /api/customers
│   └── CustomerNotFoundException.java
├── info/InfoController.java        – GET /api/info
└── error/
    ├── ApiError.java               – JSON error body
    └── GlobalExceptionHandler.java – maps exceptions to 400 / 404
```

Request flow: **Controller → Service → Repository → H2 database**.

## API endpoints

| Method | Endpoint | Description | Success | Errors |
|---|---|---|---|---|
| GET | `/api/customers` | Return all customers | 200 | – |
| GET | `/api/customers/{id}` | Return a customer by ID | 200 | 404, 400 |
| POST | `/api/customers` | Create a customer | 201 | 400 |
| PUT | `/api/customers/{id}` | Update a customer | 200 | 400, 404 |
| DELETE | `/api/customers/{id}` | Delete a customer | 204 | 404 |
| GET | `/api/customers?name=John` | Filter by first or last name (case-insensitive, partial match) | 200 | – |
| GET | `/api/info` | Student ID, application name, version | 200 | – |
| GET | `/api/customers/statistics` | Total number of customers + contributor ID (added by partner) | 200 | – |

Customer JSON:

```json
{ "id": 1, "firstName": "John", "lastName": "Smith", "email": "john.smith@example.com" }
```

Validation: `firstName`, `lastName` and `email` are required, `email` must be a valid email address.

## Example requests

All requests are also in [`requests.http`](requests.http) (IntelliJ HTTP Client).

```bash
# all customers
curl http://localhost:8081/api/customers

# one customer
curl http://localhost:8081/api/customers/1

# filter
curl "http://localhost:8081/api/customers?name=John"

# create
curl -X POST http://localhost:8081/api/customers \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Ola","lastName":"Nowak","email":"ola.nowak@example.com"}'

# update
curl -X PUT http://localhost:8081/api/customers/4 \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Ola","lastName":"Wisniewska","email":"ola.w@example.com"}'

# delete
curl -X DELETE http://localhost:8081/api/customers/4

# info
curl http://localhost:8081/api/info
```

Example error response (`GET /api/customers/999`):

```json
{
  "timestamp": "2026-12-02T14:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Customer with id 999 not found",
  "details": {}
}
```

## Screenshots

Screenshots are in the [`doc`](doc) directory:

| Screenshot | Shows |
|---|---|
| `doc/01-app-running.png` | Application running locally |
| `doc/02-get-all.png` | GET all customers |
| `doc/03-get-by-id.png` | GET customer by ID |
| `doc/04-post.png` | POST – customer created (201) |
| `doc/05-put.png` | PUT – customer updated |
| `doc/06-delete.png` | DELETE – 204 No Content |
| `doc/07-filter.png` | Filtering by name |
| `doc/08-error-404.png` | Error response (404) |
| `doc/09-statistics.png` | Statistics endpoint |
| `doc/10-info.png` | Info endpoint |

## Team collaboration (Pull Requests)

- Partner's PR in this repository (`GET /api/customers/statistics`): https://github.com/vadym73380/First-Java-CRUD-REST/pull/1
- My PR in partner's repository: https://github.com/EmirShadybekov73429/First-Java-CRUD-REST/pull/1
