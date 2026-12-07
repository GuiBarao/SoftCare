# SoftCare

Hospital management REST API built with Java and Spring Boot, covering patient care workflows and medication inventory management.

![Java](https://img.shields.io/badge/Java-23-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.1-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200?logo=flyway&logoColor=white)

## Project overview

SoftCare is a backend project that models administrative and clinical workflows within a hospital management domain. It exposes REST endpoints for managing patients, physicians, appointments, hospital admissions, medications, prescriptions and inventory replenishment requests.

The project explores relational data modeling, persistence, transaction management and business rules using the Spring ecosystem. It is a portfolio project, not a production-ready clinical system.

## Features

| Module | Implemented operations |
| --- | --- |
| Patients | Registration, listing active patients, updates and logical deletion. |
| Physicians | Registration, listing active physicians, updates and logical deletion. |
| Appointments | Registration, listing scheduled appointments, updates and retrieval of clinical notes. |
| Hospital admissions | Registration, listing and updates. |
| Medications | Registration, paginated listing, updates and deletion operations. |
| Medical prescriptions | Creation, listing by patient and deletion operations. |
| Prescription items | Creation, listing by medical prescription and deletion operations. |
| Inventory replenishment | Request creation, paginated listing, status filtering and status updates. |

### Medication inventory rule

When a medication record is updated, the application compares its current stock against 20% of its configured maximum stock. If the current quantity is below that threshold, the medication controller submits a replenishment request through the replenishment endpoint using `RestTemplate`.

```mermaid
flowchart TD
    A[Update medication] --> B[Read current and maximum stock]
    B --> C{Current stock below 20% of maximum?}
    C -->|Yes| D[POST replenishment request]
    C -->|No| E[No replenishment request]
    D --> F[Persist request]
```

This is the current implementation, not an asynchronous or event-driven inventory system.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Java 23 | Application development |
| Spring Boot 3.4.1 | Application framework |
| Spring Web | REST controllers and HTTP communication |
| Spring Data JPA | Persistence and repository abstractions |
| Jakarta Validation | Request validation on selected endpoints |
| Jakarta Transactions | Transactional write operations |
| MySQL | Relational database |
| Flyway | Versioned database schema migrations |
| Maven / Maven Wrapper | Dependency management and build |
| Spring Boot Test | Application context test |

Versions are based on the current `pom.xml` rather than the original project documentation.

## Architecture

The application is organized into REST controllers, domain-specific packages containing entities and DTOs, and persistence repositories. Controllers currently coordinate persistence and some business logic directly; a dedicated service layer is a possible future improvement.

```mermaid
flowchart LR
    A[HTTP Client] --> B[REST Controllers]
    B --> C[DTOs and Domain Entities]
    B --> D[Spring Data JPA Repositories]
    C --- D
    D --> E[(MySQL)]
    F[Flyway SQL Migrations] --> E
```

### Project structure

```text
SoftCare/
├── src/
│   ├── main/
│   │   ├── java/com/guiBarao/softCare/
│   │   │   ├── controllers/
│   │   │   ├── consulta/
│   │   │   ├── internacao/
│   │   │   ├── medicamentos/
│   │   │   ├── medico/
│   │   │   ├── paciente/
│   │   │   ├── prescricao/
│   │   │   ├── receita/
│   │   │   ├── reposicaoestoque/
│   │   │   ├── repository/
│   │   │   └── SoftCareApplication.java
│   │   └── resources/db/migration/
│   └── test/
├── pom.xml
├── mvnw
└── mvnw.cmd
```

The repository contains ten Flyway migrations, covering the initial tables and subsequent schema changes.

## Getting started

### Prerequisites

- JDK 23
- A running MySQL server and a database user with appropriate permissions
- Git
- Maven, or the Maven Wrapper included in the repository

### 1. Clone the repository

```bash
git clone https://github.com/GuiBarao/SoftCare.git
cd SoftCare
```

### 2. Configure the database

Create a local database, for example:

```sql
CREATE DATABASE softcare;
```

Set the standard Spring Boot datasource environment variables. Replace the example credentials with your local database credentials.

Linux/macOS:

```bash
export SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/softcare
export SPRING_DATASOURCE_USERNAME=your_user
export SPRING_DATASOURCE_PASSWORD=your_password
```

Windows PowerShell:

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3306/softcare'
$env:SPRING_DATASOURCE_USERNAME = 'your_user'
$env:SPRING_DATASOURCE_PASSWORD = 'your_password'
```

Keep credentials outside version control. Flyway is configured as a project dependency and is expected to apply the SQL migrations on startup when the datasource is available.

### 3. Run the application

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

The default Spring Boot address is `http://localhost:8080`. The current replenishment implementation also assumes this local address and port.

These setup instructions are derived from the repository configuration and have not yet been validated by a fresh local execution.

## REST API reference

The following routes reflect the current controller mappings. Paths retain the original Portuguese domain terminology.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/pacientes` | List active patients |
| POST | `/pacientes` | Register patient |
| PUT | `/pacientes` | Update patient |
| DELETE | `/pacientes/{id}` | Deactivate patient |
| GET | `/medicos` | List active physicians |
| POST | `/medicos` | Register physician |
| PUT | `/medicos` | Update physician |
| DELETE | `/medicos/{id}` | Deactivate physician |
| GET | `/pacientes/{idPacientes}/consultas` | List scheduled appointments |
| POST | `/pacientes/{idPacientes}/consultas` | Register appointment |
| PUT | `/pacientes/{idPacientes}/consultas` | Update appointment |
| GET | `/pacientes/{idPacientes}/consultas/{id}` | Retrieve clinical notes |
| GET | `/internacoes` | List admissions |
| POST | `/internacoes` | Register admission |
| PUT | `/internacoes` | Update admission |
| GET | `/medicamentos` | List active medications (paginated) |
| POST | `/medicamentos` | Register medication |
| PUT | `/medicamentos` | Update medication and check stock threshold |
| DELETE | `/medicamentos/{id}` | Delete medication record |
| GET | `/pacientes/{idPaciente}/receitas` | List medical prescriptions |
| POST | `/pacientes/{idPaciente}/receitas` | Create medical prescription |
| DELETE | `/pacientes/{idPaciente}/receitas/{idReceita}` | Delete medical prescription |
| GET | `/pacientes/{idPaciente}/receitas/{idReceita}/prescricoes` | List prescription items |
| POST | `/pacientes/{idPaciente}/receitas/{idReceita}/prescricoes` | Create prescription item |
| DELETE | `/pacientes/{idPaciente}/receitas/{idReceita}/prescricoes/{idPrescricao}` | Delete prescription item |
| GET | `/medicamentos/reposicoes` | List replenishment requests (paginated) |
| POST | `/medicamentos/reposicoes` | Create replenishment request |
| PUT | `/medicamentos/reposicoes` | Update replenishment status |
| GET | `/medicamentos/reposicoes/pendentes` | List pending requests |
| GET | `/medicamentos/reposicoes/aprovados` | List approved requests |
| GET | `/medicamentos/reposicoes/rejeitados` | List rejected requests |
| GET | `/medicamentos/reposicoes/finalizados` | List finalized requests |

Example requests:

```bash
curl http://localhost:8080/pacientes
curl 'http://localhost:8080/medicamentos?page=0&size=10&sort=nome,asc'
curl http://localhost:8080/medicamentos/reposicoes/pendentes
```

Request payload definitions are available in the `DadosCadastro*` and `DadosAtualizacao*` DTOs under the corresponding domain packages.

## Testing

The repository currently includes a Spring Boot application context smoke test. Run the test suite with the configured database available:

```bash
./mvnw test
```

On Windows, use `.\mvnw.cmd test` instead. Comprehensive unit and integration coverage is not yet implemented.

## Current scope and future improvements

SoftCare is an educational backend implementation. It should not be deployed with real patient information in its current state. In particular, authentication and authorization, patient-scoped access checks and clinical data protection require further work.

Potential improvements:

- Introduce a service layer and constructor-based dependency injection.
- Review patient/appointment/prescription associations and enforce resource ownership constraints.
- Replace internal HTTP calls for replenishment with explicit application services; prevent duplicate requests and review transaction boundaries.
- Add centralized exception handling and consistent API responses.
- Implement authentication and role-based authorization.
- Add unit and integration tests for domain rules and persistence.
- Document request and response schemas using OpenAPI.
- Provide reproducible local infrastructure with Docker Compose.
- Review database migrations and run the complete application against a clean database.

Billing, reminder notifications and financial reporting are outside the verified implementation and are not advertised as completed features.

## Author

Developed by [Guilherme Barão](https://github.com/GuiBarao).
