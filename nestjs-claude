# CLAUDE.md

This file documents the standards, conventions, and architectural patterns for this NestJS repository. Follow these when making changes or adding code.

---

## Project Overview

_TODO: Describe what this service does, what databases it connects to, and where it sits in the broader system._

---

## Folder Structure

```
src/
├── config/              # Configuration classes
├── constants/           # Static constants and enums
├── repositories/        # Data access layer
├── routes/              # Controllers (HTTP endpoints only — no business logic)
├── services/            # Business logic layer
├── types/               # Shared TypeScript type definitions
├── utils/               # Shared utilities (pipes, error wrappers, helpers)
├── app.module.ts        # Root module
└── main.ts              # Application entry point
```

Request flow: **Routes → Services → Repositories**

---

## Module Organization

Group providers into feature modules. Each module re-exports its providers so downstream modules only need to import the top-level module.

Use `forwardRef()` only to resolve circular dependencies between modules — not elsewhere.

---

## Naming Conventions

### Files

| Type | Pattern | Example |
|------|---------|---------|
| Controller | `*.controller.ts` | `users.controller.ts` |
| Service | `*.service.ts` | `users.service.ts` |
| Repository | `*.repository.ts` | `users.repository.ts` |
| DTO | `*.dto.ts` | `create-user.dto.ts` |
| Types | `*.types.ts` | `users.types.ts` |
| Tests | `*.spec.ts` | `users.service.spec.ts` |
| Module | `*.module.ts` | `users.module.ts` |

All file and folder names use **kebab-case**.

### Classes

| Type | Convention | Example |
|------|-----------|---------|
| Controller | `PascalCase` + `Controller` | `UsersController` |
| Service | `PascalCase` + `Service` | `UsersService` |
| Repository | `PascalCase` + `Repository` | `UsersRepository` |
| DTO | `PascalCase` + `Dto` | `CreateUserDto` |
| Config | `PascalCase` + `Config` | `AppConfig` |

### Variables and Properties

- `camelCase` for all variables, parameters, and instance properties.
- Private readonly injected dependencies: `private readonly fooService: FooService`
- No underscore prefix for private fields — use the TypeScript `private` keyword.
- Type aliases use `PascalCase`.

---

## DTO and Validation Patterns

DTOs live in `routes/<domain>/request/` (request) and `routes/<domain>/response/` (response).

### Request DTOs

Use `class-validator` decorators. Mark required fields with `!` (definite assignment). Provide inline defaults for optional fields.

```typescript
import { IsNotEmpty, IsString } from 'class-validator';

export default class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name!: string;
}
```

For query params that need type coercion, use `@Transform` and `@Type`.

### Response DTOs

Use `@ApiProperty()` for Swagger documentation.

### Global Validation Pipe

Configured in `main.ts` — do not change these options without team discussion:

```typescript
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
  forbidUnknownValues: true,
  transform: true,
}));
```

---

## Error Handling

### Response Wrappers

Use consistent response shapes across controllers:

- **`SuccessfulResponse`** → `{ status: 'success', data: unknown }`
- **`ErrorResponse`** → `{ status: 'error', data: null, message: string, stack: string }`

```typescript
async getUser(...) {
  try {
    return new SuccessfulResponse(await this.usersService.getUser(...));
  } catch (error) {
    this.logger.error('error getting user:', error);
    return new ErrorResponse(error);
  }
}
```

### NestJS Built-in Exceptions

Use these for expected HTTP errors — do not create custom exception classes unless necessary:

- `BadRequestException` — invalid input
- `NotFoundException` — resource not found
- `ConflictException` — duplicate/conflict
- `ServiceUnavailableException` — external service down

When catching and re-throwing, chain errors to preserve stack traces rather than creating a fresh `new Error(msg)`.

---

## Dependency Injection

All dependencies are injected via the constructor. Do not use property injection.

```typescript
@Injectable()
export default class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
    @InjectConfig(AppConfig) private readonly appConfig: AppConfig,
  ) {}
}
```

For config injection, always use `@InjectConfig(ConfigClass)`.

---

## Configuration Management

Config classes are plain TypeScript classes decorated with `@EnvVar()`. They are validated at startup — the process exits immediately if a required variable is missing.

```typescript
export default class AppConfig {
  @EnvVar('PORT')
  @Type(() => Number)
  @IsNumber()
  public readonly port: number = 3000;
}
```

Rules:
- Always use `public readonly`.
- Always provide a sensible default where possible.
- Use `@Type(() => Number)` / `@Type(() => String)` for primitives (env vars are always strings).
- Use `@Transform(({ value }) => value === 'true')` for booleans.
- **Never read `process.env` directly in services or controllers** — always go through a config class.

---

## API Design Conventions

### Path Conventions

- Kebab-case path segments: `/record-history`, not `/recordHistory`
- Resource identifiers as path params: `/:id/...`
- Filters and options as query params

### HTTP Methods

| Action | Method |
|--------|--------|
| Read | `GET` |
| Create | `POST` |
| Create or full update | `PUT` |
| Partial update | `PATCH` |
| Remove | `DELETE` |

### Response Shapes

**Success:**
```json
{ "status": "success", "data": { ... } }
```

**Error:**
```json
{ "status": "error", "data": null, "message": "...", "stack": "..." }
```

### Swagger

Use `@ApiTags()` on controllers and `@ApiOkResponse({ type: ResponseDto })` on handlers. Use `@ApiProperty()` on all response DTO properties.

---

## Testing Conventions

### File Naming and Location

- Test files: `*.spec.ts` (not `*.test.ts`)
- Co-located with the implementation file they test

### Structure

```typescript
import { Test } from '@nestjs/testing';

describe('UsersService', () => {
  let usersService: UsersService;

  beforeEach(async () => {
    const moduleRef = await Test.createTestingModule({
      providers: [
        UsersService,
        { provide: UsersRepository, useValue: mockUsersRepository },
      ],
    }).compile();

    usersService = moduleRef.get(UsersService);
  });

  it('should be defined', () => {
    expect(usersService).toBeDefined();
  });
});
```

### Mocking Patterns

- Use `jest.fn()` for simple stubs.
- Use `satisfies Partial<ServiceType>` for type-safe partial mocks.
- Override providers with `useValue` in `createTestingModule`.
- Spy with `jest.spyOn(service, 'method').mockResolvedValue(...)`.

---

## Code Style

### Prettier

```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 120,
  "tabWidth": 2,
  "semi": true,
  "bracketSpacing": true
}
```

### TypeScript

- `strict: true` — no implicit `any`, no implicit `null`
- `emitDecoratorMetadata: true` and `experimentalDecorators: true` (required by NestJS)

Run `npm run lint` before committing.

---

## Observability

- **Logging**: Use the injected logger. Do not use `console.log`. Set log level via `LOG_LEVEL` env var.
- **Health endpoint**: Expose a health check at `GET /health` via `@nestjs/terminus`.

---

## Common Scripts

```bash
npm run build        # TypeScript compilation
npm run start:dev    # Dev server with hot reload
npm test             # Run Jest tests
npm run test:watch   # Jest in watch mode
npm run test:cov     # Jest with coverage
npm run lint         # ESLint
```
