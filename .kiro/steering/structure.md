# Project Structure

## Root Level

- `client/` - Vue.js game client application
- `server/` - Bun WebSocket game server
- `item-images/` - Image generation microservice
- `docs/` - Project documentation
- `scripts/` - Deployment and setup scripts
- `docker/` - Docker volumes and data
- `docker-compose.yml` - Local development orchestration
- `launch.ts` - Development launcher script

## Client Structure (`client/`)

```
client/
├── src/
│   ├── components/     # Vue components for UI and game objects
│   ├── views/          # Route-level components (HomeView, GameView, SignIn, SignUp)
│   ├── stores/         # Pinia stores (game.ts)
│   ├── systems/        # Game logic systems (physics, socket, inventory, etc.)
│   ├── composables/    # Reusable composition functions
│   ├── utils/          # Utility functions (init-world, items, physics)
│   ├── assets/         # Images, CSS, and static assets
│   ├── router/         # Vue Router configuration
│   ├── App.vue         # Root component
│   └── main.ts         # Application entry point
├── public/             # Static public assets
├── iac/                # Infrastructure as code for deployment
└── [config files]      # tsconfig, vite.config, eslint.config, etc.
```

### Client Systems Architecture

Systems are independent modules that communicate via events:
- `socket-system.ts` - WebSocket connection and message routing
- `physics-system.ts` - Collision detection, movement, gravity
- `game-object-system.ts` - Game object lifecycle management
- `item-system.ts` - Item properties and state
- `inventory-system.ts` - Item storage and transfers
- `persona-system.ts` - Player character data
- `focus-system.ts` - UI focus management
- `preloader-system.ts` - Asset loading

## Server Structure (`server/`)

```
server/
├── handlers/           # WebSocket message handlers
│   ├── __tests__/      # Handler unit tests
│   ├── ping.ts
│   ├── signin.ts, signup.ts
│   ├── pull-item.ts, discard-item.ts, move-item.ts
│   ├── use-skill.ts, sell-item.ts
│   └── [other handlers]
├── state/              # Data access layer
│   ├── item-store.ts   # DynamoDB item operations
│   └── user-store.ts   # DynamoDB user operations
├── llm/                # AI integration
│   ├── model.ts        # Bedrock client
│   ├── prompts.ts      # AI prompts
│   └── word-lists/     # Item generation word lists
├── utils/              # Utility functions
│   ├── __tests__/
│   ├── message.ts      # WebSocket message formatting
│   └── password.ts     # Password hashing
├── mocks/              # Mock data for development
├── iac/                # Infrastructure as code
├── __tests__/          # Integration tests
├── server.ts           # WebSocket server entry point
├── config.ts           # Configuration management
└── types.ts            # TypeScript type definitions
```

### Server Message Handlers

Each handler follows the pattern:
- Receives `ConnectionState` and typed message
- Validates authentication if required
- Performs business logic
- Returns `{ type: string, body?: any }`

## Item Images Structure (`item-images/`)

```
item-images/
├── handlers/           # HTTP request handlers
│   └── image-handler.ts
├── lib/                # Core logic
│   └── item-image.ts   # Image generation and matching
├── state/              # Data access
│   ├── redis-client.ts # Redis connection
│   └── vector-store.ts # Vector database operations
├── scripts/            # Utility scripts
├── iac/                # Infrastructure as code
└── server.ts           # HTTP server entry point
```

## Infrastructure as Code (`*/iac/`)

Each component has its own IaC directory with:
- CloudFormation YAML templates
- `deploy.sh` deployment scripts
- Service-specific infrastructure (Fargate, DynamoDB, S3, etc.)

## Documentation (`docs/`)

- `architecture.md` - System design and data flow
- `local-setup.md` - Development environment setup
- `remote-deploy.md` - Production deployment guide
- `appsec-overview.md` - Security architecture
- `server-messages.md` - WebSocket API documentation
- `client-events.md` - Client event system documentation
- `guiding-principles.md` - Design philosophy
- `ROADMAP.md` - Future features
- `CHALLENGE.md` - Practice tasks

## Naming Conventions

- **Files**: kebab-case (e.g., `use-skill.ts`, `game-object-system.ts`)
- **Components**: PascalCase (e.g., `GameView.vue`, `PlayerCharacter.vue`)
- **Types/Interfaces**: PascalCase (e.g., `ConnectionState`, `WebSocketMessage`)
- **Functions**: camelCase (e.g., `handlePullItem`, `formatMessage`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `DYNAMODB_CONFIG`)

## Code Organization Patterns

- **Client**: Component-based UI with system-based game logic
- **Server**: Handler-based message processing with centralized state management
- **Shared**: Types defined in `types.ts`, utilities in `utils/`
- **Tests**: Co-located with source in `__tests__/` directories
- **Config**: Centralized in `config.ts` files with environment variable fallbacks
