---
name: clean-architecture
description: "Architect applications using Clean Architecture (Uncle Bob). Given a feature or project, produces layered structure with entities, use cases, repositories, and presentation following the dependency rule. Use when: clean architecture, layered architecture, separation of concerns, dependency rule, domain layer, data layer, presentation layer, use cases, repository pattern, entities, onion architecture, hexagonal architecture, ports and adapters, scaffold project structure, architecture review."
argument-hint: "Describe the feature, module, or project to architect"
---

# Clean Architecture Advisor

Designs and reviews application structure following Robert C. Martin's Clean Architecture — organizing code into layers where dependencies point inward, business logic is framework-independent, and each layer has a single axis of change.

## When to Use

- Scaffold a new feature or module with proper layer separation
- Review existing code for architecture violations
- Decide which layer a piece of code belongs in
- Set up repository pattern with dependency inversion
- Structure use cases and entities for a domain

## Core Principles (Enforce These)

1. **Dependency Rule**: Dependencies point inward only. Inner layers never know about outer layers.
2. **Separation of Concerns**: UI, business logic, and data access live in distinct layers.
3. **Framework Independence**: Core logic does not depend on frameworks, databases, or UI.
4. **Testability**: Each layer is testable in isolation.
5. **Dependency Inversion**: Domain depends on abstractions (interfaces), not concrete implementations.

## The Layers

```
┌─────────────────────────────────────────┐
│          Presentation Layer             │  ← Widgets, Pages, ViewModels, Controllers
│  (depends on Domain)                    │
├─────────────────────────────────────────┤
│            Domain Layer                 │  ← Entities, Use Cases, Repository Interfaces
│  (depends on NOTHING external)          │
├─────────────────────────────────────────┤
│             Data Layer                  │  ← Repository Impls, Data Sources, Models
│  (depends on Domain interfaces)         │
└─────────────────────────────────────────┘

  Dependency direction: Presentation → Domain ← Data
```

### Domain Layer (Innermost — No external dependencies)

| Component | Responsibility |
|-----------|---------------|
| **Entities** | Core business objects. Plain classes with data and behavior. No framework imports. |
| **Use Cases** | Single-responsibility business operations. One public method (`call` or `execute`). Orchestrate entities via repository interfaces. |
| **Repository Interfaces** | Abstract contracts for data access. Defined here, implemented in Data layer. |
| **Failures/Exceptions** | Domain-specific error types. |

### Data Layer (Implements Domain contracts)

| Component | Responsibility |
|-----------|---------------|
| **Repository Implementations** | Concrete classes implementing domain repository interfaces. Coordinate data sources. |
| **Remote Data Sources** | Fetch data from APIs, web services. Handle HTTP, serialization. |
| **Local Data Sources** | Access local storage, databases, cache. Handle CRUD. |
| **Models** | Data transfer objects with serialization (fromJson/toJson). Map to/from domain entities. |

### Presentation Layer (Outermost — Depends on Domain only)

| Component | Responsibility |
|-----------|---------------|
| **Pages/Screens** | Full UI screens. Compose widgets, delegate logic to ViewModels/BLoCs. |
| **Widgets** | Reusable UI components. Display data, handle user input. No business logic. |
| **ViewModels/Presenters/BLoCs** | Manage UI state. Call use cases. Transform domain data for display. |
| **DI Setup** | Wire dependencies. Inject use cases and repositories into presentation components. |

## Language Detection

Infer the language from the workspace (file extensions, project files). Generate all examples in that language. If ambiguous, ask. Use idiomatic patterns per language:

| Language | Interfaces | DI Approach | Async | Project Structure |
|----------|-----------|-------------|-------|-------------------|
| **C#** | `interface` keyword | `IServiceCollection` / built-in DI | `async Task<T>` | Solution with class library projects per layer |
| **Java/Kotlin** | `interface` keyword | Spring `@Component`/`@Autowired` or Dagger/Hilt | `CompletableFuture<T>` / `suspend fun` | Gradle/Maven modules per layer |
| **TypeScript** | `interface` keyword | tsyringe, InversifyJS, or NestJS `@Injectable()` | `Promise<T>` | `src/` folders per layer |
| **Python** | `ABC` / `Protocol` | `dependency-injector`, manual constructor injection | `async def` / `Awaitable[T]` | Package per layer |
| **Dart/Flutter** | `abstract class` | GetIt, Provider, Riverpod | `Future<T>` | `lib/features/` per layer |
| **Go** | Implicit interfaces | Wire, manual constructor injection | Channels / context | `internal/` packages per layer |

## Procedure

### Step 1: Identify the Feature

Clarify what the user is building. Extract:
- The core business concept (→ Entity)
- The operations needed (→ Use Cases)
- The data sources involved (→ Data Sources, Repository)
- The UI interactions (→ Pages, ViewModels)

### Step 2: Design Domain Layer First

Always start from the inside out. Generate examples in the detected workspace language.

1. **Define the Entity** — plain class, no framework dependencies:

**C#:**
```csharp
public class User
{
    public string Id { get; }
    public string Name { get; }
    public string Email { get; }

    public User(string id, string name, string email)
    {
        Id = id;
        Name = name;
        Email = email;
    }
}
```

**TypeScript:**
```typescript
export class User {
  constructor(
    public readonly id: string,
    public readonly name: string,
    public readonly email: string
  ) {}
}
```

**Python:**
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    id: str
    name: str
    email: str
```

2. **Define the Repository Interface** — abstract contract:

**C#:**
```csharp
public interface IUserRepository
{
    Task<User> GetByIdAsync(string id);
    Task CreateAsync(User user);
    Task<IReadOnlyList<User>> GetAllAsync();
}
```

**TypeScript:**
```typescript
export interface UserRepository {
  getById(id: string): Promise<User>;
  create(user: User): Promise<void>;
  getAll(): Promise<User[]>;
}
```

**Python:**
```python
from abc import ABC, abstractmethod

class UserRepository(ABC):
    @abstractmethod
    async def get_by_id(self, id: str) -> User: ...

    @abstractmethod
    async def create(self, user: User) -> None: ...
```

3. **Define Use Cases** — one per business operation:

**C#:**
```csharp
public class GetUserByIdUseCase
{
    private readonly IUserRepository _repository;

    public GetUserByIdUseCase(IUserRepository repository)
    {
        _repository = repository;
    }

    public Task<User> ExecuteAsync(string id) => _repository.GetByIdAsync(id);
}
```

**TypeScript:**
```typescript
export class GetUserById {
  constructor(private readonly repository: UserRepository) {}

  async execute(id: string): Promise<User> {
    return this.repository.getById(id);
  }
}
```

**Python:**
```python
class GetUserById:
    def __init__(self, repository: UserRepository):
        self._repository = repository

    async def execute(self, id: str) -> User:
        return await self._repository.get_by_id(id)
```

### Step 3: Design Data Layer

1. **Define the Model** — adds serialization to the entity shape:

**C#:**
```csharp
public class UserDto
{
    public string Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }

    public User ToEntity() => new User(Id, Name, Email);
    public static UserDto FromEntity(User user) => new UserDto { Id = user.Id, Name = user.Name, Email = user.Email };
}
```

**TypeScript:**
```typescript
export class UserModel {
  constructor(public id: string, public name: string, public email: string) {}

  static fromJson(json: Record<string, unknown>): UserModel { ... }
  toEntity(): User { return new User(this.id, this.name, this.email); }
}
```

2. **Implement Data Sources and Repository** — fulfills domain interface:

**C#:**
```csharp
public class UserRepositoryImpl : IUserRepository
{
    private readonly HttpClient _httpClient;
    private readonly IUserCacheSource _cache;

    public UserRepositoryImpl(HttpClient httpClient, IUserCacheSource cache)
    {
        _httpClient = httpClient;
        _cache = cache;
    }

    public async Task<User> GetByIdAsync(string id)
    {
        var dto = await _httpClient.GetFromJsonAsync<UserDto>($"/users/{id}");
        return dto.ToEntity();
    }
}
```

### Step 4: Design Presentation Layer

1. **ViewModel/Controller** — calls use cases, manages state:

**C# (ASP.NET):**
```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly GetUserByIdUseCase _getUserById;

    public UsersController(GetUserByIdUseCase getUserById)
    {
        _getUserById = getUserById;
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<User>> Get(string id)
    {
        var user = await _getUserById.ExecuteAsync(id);
        return Ok(user);
    }
}
```

**TypeScript (Express/NestJS):**
```typescript
export class UserController {
  constructor(private readonly getUserById: GetUserById) {}

  async get(req: Request, res: Response) {
    const user = await this.getUserById.execute(req.params.id);
    res.json(user);
  }
}
```

### Step 5: Define Folder Structure

Generate the folder structure for the feature, adapted to the detected language:

**C# (.NET Solution):**
```
Solution/
├── MyApp.Domain/              # Class library — no external dependencies
│   ├── Entities/
│   │   └── User.cs
│   ├── Interfaces/            # Repository interfaces
│   │   └── IUserRepository.cs
│   └── UseCases/
│       └── GetUserByIdUseCase.cs
├── MyApp.Infrastructure/      # Class library — implements Domain interfaces
│   ├── Data/
│   │   ├── UserDto.cs
│   │   └── UserRepositoryImpl.cs
│   ├── Services/
│   └── DependencyInjection.cs # Extension method for IServiceCollection
├── MyApp.Application/         # (Optional) orchestration between domain and infra
│   └── ...
└── MyApp.Api/                 # Startup project — Presentation layer
    ├── Controllers/
    │   └── UsersController.cs
    ├── Program.cs             # DI composition root
    └── appsettings.json
```

**TypeScript (Node.js):**
```
src/
├── domain/
│   ├── entities/
│   ├── interfaces/
│   └── use-cases/
├── infrastructure/
│   ├── repositories/
│   ├── data-sources/
│   └── models/
├── presentation/
│   ├── controllers/
│   └── middleware/
├── di/
│   └── container.ts
└── main.ts
```

**Python:**
```
src/
├── domain/
│   ├── entities/
│   ├── repositories/          # ABC interfaces
│   └── use_cases/
├── infrastructure/
│   ├── repositories/          # Implementations
│   ├── models/
│   └── data_sources/
├── presentation/
│   ├── routes/
│   └── schemas/
├── di/
│   └── container.py
└── main.py
```

**Dart/Flutter:**
```
lib/
├── core/
│   ├── error/
│   ├── usecases/
│   └── di/
├── features/
│   └── <feature_name>/
│       ├── domain/
│       │   ├── entities/
│       │   ├── repositories/
│       │   └── usecases/
│       ├── data/
│       │   ├── models/
│       │   ├── datasources/
│       │   └── repositories/
│       └── presentation/
│           ├── pages/
│           ├── widgets/
│           └── bloc/
```

### Step 6: Validate Architecture

Check for these violations:

| Violation | Detection | Fix |
|-----------|-----------|-----|
| Domain imports framework packages | `import 'package:flutter'` in domain/ | Move framework-dependent code to data or presentation |
| Presentation accesses data layer directly | Page/ViewModel imports from data/ | Route through use cases and domain interfaces |
| Data layer exposes implementation details | Repository returns Models instead of Entities | Map Models → Entities in repository impl |
| Use case does too much | Use case has multiple responsibilities | Split into separate use cases |
| Entity has serialization logic | Entity has fromJson/toJson | Move to Model in data layer |
| Circular dependencies | Layer A imports B, B imports A | Introduce interface in domain layer |

## Response Format

```
## Clean Architecture: [Feature Name]

### Entities
[entity definitions]

### Repository Interface
[abstract contract]

### Use Cases
[one class per operation]

### Models
[data layer models with serialization]

### Data Sources
[abstract + implementation]

### Repository Implementation
[concrete class implementing domain interface]

### Presentation
[ViewModel/BLoC + Page outline]

### Folder Structure
[tree view]
```

## Dependency Injection (DI) Setup

DI is critical for Clean Architecture — it's how outer layers provide concrete implementations to inner layer interfaces without violating the dependency rule. Always include DI configuration.

### Composition Root

Register all dependencies in one place (the composition root), typically at the application entry point. Inner layers define interfaces; the composition root wires implementations.

**C# (.NET — Built-in DI):**
```csharp
// Infrastructure/DependencyInjection.cs
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services)
    {
        services.AddScoped<IUserRepository, UserRepositoryImpl>();
        services.AddHttpClient<IUserRemoteDataSource, UserRemoteDataSource>();
        return services;
    }

    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddScoped<GetUserByIdUseCase>();
        services.AddScoped<CreateUserUseCase>();
        return services;
    }
}

// Program.cs (Composition Root)
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddInfrastructure();
builder.Services.AddApplication();
```

**C# — Service Lifetimes:**

| Lifetime | When to Use | Example |
|----------|-------------|----------|
| `Scoped` | Per-request; default for repositories and use cases | `AddScoped<IUserRepository, UserRepositoryImpl>()` |
| `Transient` | Lightweight, stateless services | `AddTransient<IValidator, UserValidator>()` |
| `Singleton` | Shared state, caches, configuration | `AddSingleton<ICacheService, MemoryCacheService>()` |

**TypeScript (tsyringe):**
```typescript
// di/container.ts
import { container } from 'tsyringe';

container.register<UserRepository>('UserRepository', { useClass: UserRepositoryImpl });
container.register(GetUserById, { useClass: GetUserById });

export { container };
```

**TypeScript (NestJS):**
```typescript
@Module({
  providers: [
    { provide: 'UserRepository', useClass: UserRepositoryImpl },
    GetUserByIdUseCase,
  ],
  controllers: [UsersController],
})
export class UsersModule {}
```

**Python (dependency-injector):**
```python
from dependency_injector import containers, providers

class Container(containers.DeclarativeContainer):
    user_repository = providers.Singleton(UserRepositoryImpl)
    get_user_by_id = providers.Factory(GetUserById, repository=user_repository)
```

**Dart/Flutter (GetIt):**
```dart
final sl = GetIt.instance;

void init() {
  sl.registerLazySingleton<UserRepository>(() => UserRepositoryImpl(
    remoteDataSource: sl(),
    localDataSource: sl(),
  ));
  sl.registerFactory(() => GetUserById(sl()));
}
```

### DI Rules for Clean Architecture

1. **Register in layers**: Each layer provides an extension method or module to register its own types
2. **Interfaces in Domain, implementations in Infrastructure/Data**: The composition root wires them
3. **No service locator in domain**: Domain layer never calls the DI container directly
4. **Constructor injection only**: Prefer constructor injection over property or method injection
5. **One composition root**: All wiring happens at startup, not scattered through the codebase

## Architecture Review Mode

When reviewing existing code, check:
1. Does the dependency rule hold? (no inward → outward imports)
2. Is business logic in use cases, not in ViewModels or repositories?
3. Are repository interfaces in domain, implementations in data?
4. Can you test domain logic without any framework?
5. Is each use case single-responsibility?
6. Is DI configured correctly? (interfaces registered, no service locator anti-pattern)
7. Are service lifetimes appropriate? (no singleton repositories holding scoped state)

Report violations with file references and specific fixes.
