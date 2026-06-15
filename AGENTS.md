# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Non-Obvious Project Specifics

### Authentication & Password Handling
- **CRITICAL**: Passlib with bcrypt 4.0.1 is used (not 5.x) due to compatibility issues with password length validation during initialization
- Password context configured with `bcrypt__rounds=12` in [`app/auth.py`](app/auth.py:20)
- JWT tokens expire in 30 minutes (configurable via `ACCESS_TOKEN_EXPIRE_MINUTES`)

### Database Quirks
- SQLite database path is `/app/data/orders.db` inside container (mounted volume)
- Database tables are auto-created on startup via `Base.metadata.create_all(bind=engine)` in [`app/main.py`](app/main.py:16)
- No migration system - schema changes require manual database recreation

### Email Validation
- Requires `pydantic[email]` package (not just `pydantic`) for `EmailStr` type in schemas
- Must include `email-validator` dependency explicitly in requirements.txt

### Container Specifics
- Container name is `order-rest-api` (not `order-api`) - defined in docker-compose.yml
- Database persists in `./data` volume mount (created automatically)
- Health check endpoint `/health` used by docker-compose for container monitoring

### API Behavior
- All endpoints except `/`, `/health`, `/register`, `/login` require JWT authentication
- Order updates (PATCH) are shop_owner role only - enforced by `require_shop_owner` dependency
- Order status must be one of: `pending`, `processing`, `completed`, `cancelled` (enum in models)

### Development Commands
- Rebuild after code changes: `docker-compose up -d --build`
- View logs: `docker-compose logs --tail=20`
- The application does NOT auto-reload on code changes inside container