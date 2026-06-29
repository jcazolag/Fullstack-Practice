# fullstack-practice

Full stack practice project built with Spring Boot, Angular, MySQL, Docker Compose, and Git.

## Requirements

Make sure you have installed:

- Git
- Docker
- Docker Compose
- Java
- Node.js
- Angular CLI

## Getting started

Clone the repository and create your local environment file:

```bash
cp .env.example .env
```

Update the values in `.env` according to your local setup.

Start the development services with:

```bash
docker compose up -d
```

Check running services:

```bash
docker compose ps
```

Stop the environment:

```bash
docker compose down
```

Remove containers and volumes:

```bash
docker compose down -v
```

## Environment variables

This project does not version the `.env` file. Use `.env.example` as the base template for local configuration.

The environment file is used to define values such as:

- MySQL credentials
- Container names
- Exposed ports
- Compose project name

## Development

The project is intended to evolve in these layers:

- Backend: Spring Boot
- Frontend: Angular
- Database: MySQL
- Local environment: Docker Compose

As the project grows, backend and frontend services will be integrated into the Compose workflow.

## Commit convention

This repository follows a simplified Conventional Commits style:

```text
type(scope): description
```

The `scope` is optional.

Examples:

```text
chore(docker): add mysql service
docs(readme): update setup instructions
feat(backend): add user entity
fix(frontend): handle empty state
test(backend): add user service tests
```

### Common commit types

- `feat`: new functionality
- `fix`: bug fixes
- `chore`: maintenance or configuration changes
- `docs`: documentation changes
- `test`: test-related changes
- `refactor`: internal improvements without changing behavior

## License

This project is for learning and practice purposes.

## Author

Juan Camilo Anzola Gomez
