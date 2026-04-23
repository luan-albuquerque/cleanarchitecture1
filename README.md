# CleanArchitecture

Projeto de referência em **C# / ASP.NET Core 7** que demonstra a **Arquitetura Limpa** (Clean Architecture) com o padrão **CQRS** aplicado a um CRUD de usuários.

---

## Diagrama da Arquitetura Limpa

```mermaid
%%{init: {'theme': 'dark', 'flowchart': {'curve': 'basis'}}}%%
flowchart LR

    %% ── ATOR EXTERNO ──────────────────────────────────────────────────────
    Client(["👤  Cliente\n     HTTP"])

    %% ── CAMADA DE APRESENTAÇÃO ───────────────────────────────────────────
    subgraph PRES["🟣  APRESENTAÇÃO  —  CleanArchitecture.WebAPI"]
        CTRL{{"UsersController\nGET · POST\nPUT · DELETE\n/api/users"}}
    end

    %% ── CAMADA DE APLICAÇÃO ──────────────────────────────────────────────
    subgraph APP["🔵  APLICAÇÃO  —  CleanArchitecture.Application"]
        direction TB

        subgraph CQRS["CQRS via MediatR"]
            direction LR
            CMD{{"CreateUserHandler\nUpdateUserHandler\nDeleteUserHandler"}}
            QRY{{"GetAllUserHandler"}}
        end

        subgraph PIPELINE["Pipeline"]
            direction LR
            VAL{{"ValidationBehavior\n〈 FluentValidation 〉"}}
            MAP{{"AutoMapper Profiles\n〈 Request ↔ Domain ↔ Response 〉"}}
        end

        subgraph IFACES["Interfaces — contratos de saída"]
            direction LR
            IREPO{{"⬡  IUserRepository"}}
            IBASE{{"⬡  IBaseRepository‹T›"}}
            IUW{{"⬡  IUnitOfWork"}}
        end
    end

    %% ── CAMADA DE DOMÍNIO ────────────────────────────────────────────────
    subgraph DOM["⬛  DOMÍNIO  —  CleanArchitecture.Domain"]
        direction LR
        ENT(["User\n(Entidade)"])
        BASE(["BaseEntity\nId · DateCreated\nDateUpdated · DateDeleted"])
    end

    %% ── CAMADA DE INFRAESTRUTURA ─────────────────────────────────────────
    subgraph INFRA["🟠  INFRAESTRUTURA  —  CleanArchitecture.Persistence"]
        direction TB
        CTX["🗄  AppDbContext\nEntity Framework Core\nSQLite"]
        REPO["UserRepository\nBaseRepository‹T›"]
        UOW["UnitOfWork\nSaveChangesAsync"]
    end

    %% ── FLUXO DE COMUNICAÇÃO ─────────────────────────────────────────────
    Client   --   "HTTP Request"      -->  CTRL
    CTRL     --   "envia IRequest"    -->  VAL
    VAL      --   "válido → passa"    -->  CMD
    VAL      --   "válido → passa"    -->  QRY
    CMD      --   "usa  ▶"            -->  IREPO
    CMD      --   "usa  ▶"            -->  IUW
    QRY      --   "usa  ▶"            -->  IREPO
    CMD      -. "mapeia com"      .-> MAP
    QRY      -. "mapeia com"      .-> MAP
    IREPO    --   "implementa"        -->  REPO
    IUW      --   "implementa"        -->  UOW
    REPO     --   "persiste em"       -->  CTX
    UOW      --   "commit em"         -->  CTX
    CMD      -. "opera em"        .-> ENT
    QRY      -. "retorna"         .-> ENT
    ENT      --   "herda"             -->  BASE

    %% ── ESTILOS POR CAMADA ───────────────────────────────────────────────
    classDef presStyle   fill:#2d1b4e,stroke:#c77dff,color:#ffffff,stroke-width:2px
    classDef appStyle    fill:#0f3460,stroke:#4895ef,color:#ffffff,stroke-width:2px
    classDef portStyle   fill:#1b4332,stroke:#52b788,color:#ffffff,stroke-width:2px
    classDef domStyle    fill:#0d1117,stroke:#a8dadc,color:#a8dadc,stroke-width:1px
    classDef infraStyle  fill:#1a2744,stroke:#f4a261,color:#ffffff,stroke-width:2px
    classDef clientStyle fill:#3d0000,stroke:#e63946,color:#ffffff,stroke-width:2px

    class CTRL presStyle
    class CMD,QRY,VAL,MAP appStyle
    class IREPO,IBASE,IUW portStyle
    class ENT,BASE domStyle
    class CTX,REPO,UOW infraStyle
    class Client clientStyle
```

### Legenda de cores

| Cor | Camada | Papel na Arquitetura |
|---|---|---|
| 🔴 Vermelho | Cliente HTTP | Ator externo que dispara requisições |
| 🟣 Roxo | Apresentação | Traduz HTTP → chamada ao núcleo (`UsersController`) |
| 🔵 Azul | Aplicação | Orquestra casos de uso via CQRS + MediatR |
| 🟢 Verde | Interfaces (Ports) | Contratos que isolam a aplicação da infraestrutura |
| ⬛ Escuro | Domínio | Entidades e regras de negócio puras, sem dependências |
| 🟠 Laranja | Infraestrutura | Implementa repositórios e persistência (EF Core + SQLite) |

---

## Estrutura de Projetos

```
CleanArchitecture.sln
│
├── Core/
│   ├── CleanArchitecture.Domain/          # Núcleo puro — sem dependências externas
│   │   ├── Common/
│   │   │   └── BaseEntity.cs             # Id, DateCreated, DateUpdated, DateDeleted
│   │   ├── Entities/
│   │   │   └── User.cs                   # Email, Name
│   │   └── Interfaces/
│   │       ├── IBaseRepository.cs        # CRUD genérico
│   │       ├── IUserRepository.cs        # + GetByEmail
│   │       └── IUnitOfWork.cs            # Commit(CancellationToken)
│   │
│   └── CleanArchitecture.Application/    # Casos de uso e orquestração
│       ├── Services/
│       │   └── ServiceExtensions.cs      # Registro de DI (MediatR, AutoMapper, Validators)
│       ├── Shared/Behavior/
│       │   └── ValidationBehavior.cs     # Pipeline MediatR + FluentValidation
│       └── UseCases/
│           ├── CreateUser/               # Handler · Request · Response · Validator · Mapper
│           ├── GetAllUser/               # Handler · Request · Response · Validator · Mapper
│           ├── UpdateUser/               # Handler · Request · Response · Validator · Mapper
│           └── DeleteUser/               # Handler · Request · Response · Validator · Mapper
│
├── Infrastructure/
│   └── CleanArchitecture.Persistence/    # Adaptador de persistência
│       ├── Context/
│       │   └── AppDbContext.cs           # DbContext — EF Core + SQLite
│       ├── Repositories/
│       │   ├── BaseRepository.cs         # Implementação genérica de IBaseRepository<T>
│       │   ├── UserRepository.cs         # Implementação de IUserRepository
│       │   └── UnitOfWork.cs             # Implementação de IUnitOfWork
│       └── ServiceExtensions.cs          # Registro de DI (DbContext, Repos, UoW)
│
├── Presentation/
│   └── CleanArchitecture.WebAPI/         # Adaptador de entrada — REST API
│       ├── Controllers/
│       │   └── UsersController.cs        # GET · POST · PUT · DELETE /api/users
│       ├── Extensions/
│       │   └── CorsPolicyExtensions.cs
│       └── Program.cs                    # Bootstrap e configuração da aplicação
│
└── Test/
    └── CleanArchitecture.UnitTest/        # Testes com xUnit
```

---

## Conceitos da Arquitetura Limpa

| Conceito | Descrição | Exemplos no projeto |
|---|---|---|
| **Regra de Dependência** | Dependências apontam sempre para dentro (→ Domínio) | `Application` referencia `Domain`; `Persistence` referencia `Application` |
| **Domínio isolado** | Entidades sem dependência de frameworks ou infraestrutura | `User`, `BaseEntity` |
| **Interfaces como contratos** | A camada de Aplicação define o *que* precisa, sem saber *como* | `IUserRepository`, `IUnitOfWork` |
| **CQRS** | Separação entre operações de escrita (Commands) e leitura (Queries) | `CreateUserHandler`, `UpdateUserHandler`, `DeleteUserHandler` vs `GetAllUserHandler` |
| **Pipeline de validação** | Validação automática antes de qualquer Handler ser executado | `ValidationBehavior<TRequest, TResponse>` |
| **Unit of Work** | Garante consistência transacional ao persistir mudanças | `IUnitOfWork` → `UnitOfWork.Commit()` |
| **Repository Pattern** | Abstrai o acesso a dados; a aplicação nunca toca o EF Core diretamente | `IBaseRepository<T>`, `IUserRepository` |

---

## Fluxo de uma Requisição

```
HTTP Request
    │
    ▼
UsersController          ← Apresentação: deserializa e envia IRequest via MediatR
    │
    ▼
ValidationBehavior       ← Pipeline: valida com FluentValidation antes do Handler
    │
    ▼
XxxUserHandler           ← Aplicação: orquestra a lógica de negócio
    │
    ├── IUserRepository  ← Interface (contrato) — nunca a implementação concreta
    │       │
    │       ▼
    │   UserRepository   ← Infraestrutura: consulta/persiste via EF Core
    │
    └── IUnitOfWork
            │
            ▼
        UnitOfWork       ← Infraestrutura: SaveChangesAsync no SQLite
```

---

## Stack

| Tecnologia | Uso |
|---|---|
| **C# / .NET 7** | Linguagem e plataforma |
| **ASP.NET Core 7 (Web API)** | Camada de apresentação REST |
| **Entity Framework Core** | ORM para acesso a dados |
| **SQLite** | Banco de dados (desenvolvimento) |
| **MediatR 12** | Implementação do padrão CQRS |
| **AutoMapper 12** | Mapeamento Request ↔ Domain ↔ Response |
| **FluentValidation 11** | Validação de entradas com pipeline MediatR |
| **Swagger / Swashbuckle** | Documentação e exploração da API |
| **xUnit** | Framework de testes unitários |

---

## Como Executar

```bash
# Restaurar dependências e executar a API
dotnet run --project CleanArchitecture.WebAPI
```

A API estará disponível com Swagger em `/swagger`.

### Endpoints disponíveis

| Método | Rota | Handler | Descrição |
|---|---|---|---|
| `GET` | `/api/users` | `GetAllUserHandler` | Lista todos os usuários |
| `POST` | `/api/users` | `CreateUserHandler` | Cadastra novo usuário |
| `PUT` | `/api/users/{id}` | `UpdateUserHandler` | Atualiza um usuário |
| `DELETE` | `/api/users/{id}` | `DeleteUserHandler` | Remove um usuário |
