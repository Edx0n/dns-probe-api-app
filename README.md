# DNS Probe API

![badge0](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white) ![badge1](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white) ![badge2](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
A performant, lightweight DNS record lookup and management service built with Java 21 and Spring Boot.

## Features
- RESTful API for DNS record management (A, AAAA, MX, TXT, CNAME, NS).
- In-memory data persistence.
- Input validation with Jakarta Validation.
- Bulk domain support ready.

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
### Prerequisites
- JDK 21
- Maven 3.9+

### Run
```bash
./mvnw spring-boot:run
```

## API Reference
| Method | Path | Description |
| --- | --- | --- |
| GET | /api/records | List all records |
| GET | /api/records/{id} | Get record by ID |
| POST | /api/records | Create new record |
| DELETE | /api/records/{id} | Delete record |

## Project Structure
```
src/main/java/dev/edx0n/dnsprobeapi/
├── controller/   # REST Controllers
├── dto/          # Data Transfer Objects
├── model/        # Domain Models
├── service/      # Business Logic
└── store/        # In-memory Repository
```

## Available Scripts
- `./mvnw spring-boot:run` - Start the API
- `./mvnw test` - Run tests

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)