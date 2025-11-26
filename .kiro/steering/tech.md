# Technology Stack

## Runtime & Package Management

- **Bun**: Primary JavaScript runtime and package manager for all components
- **Node 22**: TypeScript configuration targets Node 22

## Client Stack

- **Vue 3**: Frontend framework using Composition API
- **Pinia**: State management
- **Vue Router 4**: Client-side routing
- **Vite**: Build tool and dev server
- **TypeScript**: Type safety throughout
- **Vitest**: Unit testing framework
- **ESLint + Prettier**: Code quality and formatting

## Server Stack

- **Bun**: WebSocket server runtime
- **ws**: WebSocket library
- **AWS SDK**: DynamoDB, Bedrock, Cognito, S3 clients
- **Redis**: Caching layer (MemoryDB in production)
- **Sharp**: Image processing

## AI Services (AWS Bedrock)

- **Amazon Nova Pro**: Item generation and crafting
- **Anthropic Claude Sonnet 3.7/4**: Item generation and crafting
- **Amazon Nova Canvas**: Image generation
- **Amazon Titan Text Embeddings v2**: Vector embeddings for image matching

## Infrastructure

- **DynamoDB**: Primary data store (tables: Items, Inventory, Location, Users, Usernames, Persona)
- **Amazon Cognito**: Authentication and authorization
- **S3 + CloudFront**: Image storage and delivery
- **MemoryDB**: Vector database for image matching
- **Docker/Podman**: Local development environment

## Common Commands

### Development

```bash
# Launch full stack locally (from root)
podman compose build && podman compose up --watch --remove-orphans --timeout 0 --force-recreate

# Or with Docker
docker compose build && docker compose up --watch --remove-orphans --timeout 0 --force-recreate

# Client only (from client/)
bun run dev

# Server only (from server/)
bun --watch server.ts

# Item images service (from item-images/)
bun run dev
```

### Testing

```bash
# Client tests (from client/)
bun run test:unit

# Server tests (from server/)
bun test
```

### Building

```bash
# Client build (from client/)
bun run build

# Type checking (from client/)
bun run type-check
```

### Code Quality

```bash
# Lint and fix (from client/)
bun run lint

# Format (from client/)
bun run format
```

### Setup

```bash
# Check dependencies
./scripts/check-dependencies.sh

# Deploy Cognito
./scripts/deploy-cognito.sh game-auth

# Bootstrap DynamoDB tables (in container)
podman exec server bun run /app/bootstrap-local-dynamodb.js
```

## Configuration Patterns

- Environment variables loaded from `/shared/.env` in containers or `dev.env` in root
- Config files: `server/config.ts`, `item-images/config.ts`
- TypeScript configs use project references pattern
- WebSocket communication on port 8080, client dev server on port 5173
