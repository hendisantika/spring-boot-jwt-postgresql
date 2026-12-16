# spring-boot-jwt-postgresql

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-jwt-postgresql/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-jwt-postgresql/actions/workflows/maven.yml)

REST API for user sign-up and sign-in, secured with RSA-signed JWTs and backed by PostgreSQL.

## Tech Stack

- Java 25
- Spring Boot 4 (Web, Security, Data JPA, Validation)
- PostgreSQL
- springdoc-openapi (Swagger UI)
- JUnit and Testcontainers

## Prerequisites

- JDK 25
- Docker, for the tests (Testcontainers) and Docker Compose

Maven does not need to be installed; use the included wrapper (`./mvnw`).

## Run Locally

The default configuration in `src/main/resources/application.properties` expects a `users` database on
`localhost:5432`. To start one with Docker:

```
$ docker run -d --name jwt-postgres -p 5432:5432 -e POSTGRES_PASSWORD=hendi34 -e POSTGRES_DB=users postgres
```

Then start the application:

```
$ ./mvnw spring-boot:run
```

The API is available at http://localhost:8080 and Swagger UI at http://localhost:8080/swagger-ui.

## Build and Test

```
$ ./mvnw clean verify
```

## Run with Docker Compose

Build the jar and the image, then start the application together with PostgreSQL:

```
$ ./mvnw clean package
$ docker build -t hendisantika/jwt:v1 .
$ docker compose up
```

## API Endpoints

| Method | Path                           | Description                          | Bearer token |
|--------|--------------------------------|--------------------------------------|--------------|
| POST   | `/api/auth/signup`             | Register a new user                  | No           |
| POST   | `/api/auth/signin`             | Sign in and get a JWT                | No           |
| GET    | `/api/auth/name`               | Get the name from the token          | Yes          |
| GET    | `/api/auth/update?name={name}` | Update the name of the token's user  | Yes          |

Sign up:

```
$ curl -X POST http://localhost:8080/api/auth/signup \
    -H 'Content-Type: application/json' \
    -d '{"phoneNumber":"081321411800","name":"Uzumaki Naruto","password":"Naruto2023!"}'
```

Sign in:

```
$ curl -X POST http://localhost:8080/api/auth/signin \
    -H 'Content-Type: application/json' \
    -d '{"phoneNumber":"081321411800","password":"Naruto2023!"}'
```

Use the returned token, which is valid for 5 minutes:

```
$ curl http://localhost:8080/api/auth/name -H 'Authorization: Bearer <token>'
```

## CI and Dependency Updates

- GitHub Actions builds and tests every push and pull request to `main` with JDK 25.
- Dependabot checks Maven daily, and GitHub Actions and the Docker base image weekly. Minor and patch Maven
  updates are grouped; major updates get their own pull request.

## Generate Public and Private Key

The application reads `public.txt` and `private.txt` from `src/main/resources`. The keys in this repository are
public samples: generate your own before deploying, and do not commit them.

Generate an RSA keypair
```
$ openssl genrsa -out keypair.pem 2048
```

Generate public key
```
$ openssl rsa -in keypair.pem -pubout -out public.txt
```

Generate private key
```
$ openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt -in keypair.pem -out private.txt
```

Sample public key
```
-----BEGIN PUBLIC KEY-----
MIIBIjA...xxxxxx....QAB
-----END PUBLIC KEY-----
```

Sample private key
```
-----BEGIN PRIVATE KEY-----
MII....xxxxx.....C/o/q6k
-----END PRIVATE KEY-----
```
