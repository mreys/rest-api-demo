# Advanced Mode Rules

## Non-Obvious Coding Patterns (with MCP/Browser access)

### Import Requirements
- `EmailStr` from pydantic requires `pydantic[email]` AND `email-validator` packages
- Both must be in requirements.txt or email validation will fail at runtime

### Authentication Implementation
- Password hashing MUST use `CryptContext(schemes=["bcrypt"], deprecated="auto", bcrypt__rounds=12)`
- bcrypt version MUST be 4.0.1 (not 5.x) - newer versions break password validation on initialization
- JWT secret key defaults to insecure value - must be overridden via environment variable in production

### Database Patterns
- Database initialization happens in main.py via `Base.metadata.create_all(bind=engine)`
- No migration system exists - schema changes require dropping and recreating database
- SQLite path inside container is `/app/data/orders.db` (not `./orders.db`)

### Endpoint Authorization
- Use `Depends(get_current_user)` for any authenticated endpoint
- Use `Depends(require_shop_owner)` specifically for shop owner-only endpoints
- Never check `current_user.role` manually - use the dependency injection pattern

### Model Constraints
- OrderStatus enum values are hardcoded in models.py - changing requires database recreation
- User.role must be exactly "customer" or "shop_owner" (validated in schemas.py)
- Order timestamps use `server_default=func.now()` and `onupdate=func.now()` - don't set manually

### Container Development
- Code changes require `docker-compose up -d --build` - no hot reload inside container
- Database persists in `./data` directory (volume mount) - survives container restarts
- Health check at `/health` endpoint - docker-compose uses this for monitoring