# Token Vault Demo

A small Spring Boot service for tokenizing and detokenizing account numbers.

## What this does

- Stores account number and token pairs in an in-memory H2 database
- Generates a stable token for an account if one does not already exist
- Looks up account numbers again when a token is provided
- Handles unique account and token constraints safely

## Technologies used

- Java 17
- Spring Boot 3.5.14
- Spring Data JPA
- H2 in-memory database
- Maven build

## How to run

From the project root:

```bash
./mvnw spring-boot:run
```

The service starts on port `8080` by default.

## API

- `POST /tokenize` – create or retrieve a token for an account number
- `POST /detokenize` – find the original account number for a token

The controller accepts and returns JSON payloads.

## Notes

- The database is in-memory, so data is not preserved across restarts.
- The application enforces unique account numbers and tokens at the database level.
- Tests are included for service behavior and controller integration.
