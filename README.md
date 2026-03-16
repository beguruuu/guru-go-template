# GURU Go Backend Template

Go (Gin + pgx) backend template for GURU AI platform sandbox projects.

## Stack
- **Gin** — HTTP framework
- **pgx/v5** — PostgreSQL driver with connection pooling
- **Air** — Hot reload during development
- **godotenv** — Environment variable loading

## Environment Variables
- `PORT` — Server port (default: 8080)
- `DATABASE_URL` — PostgreSQL connection string
- `DATABASE_SCHEMA` — PostgreSQL schema name for isolation

## Development
```bash
# With Air (hot reload)
air

# Without Air
go run .
```

## How It Works
- `ensureSchema()` creates tables with `CREATE TABLE IF NOT EXISTS` on every start
- Each project gets its own PostgreSQL schema for isolation
- The AI modifies `main.go` to add routes, handlers, and schema definitions
