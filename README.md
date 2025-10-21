Atenção, informações básicas para rodar o projeto;

Rode com: docker compose up

Usuários para login:
joao.lima
maria.silva

senha: senha123

comando para testes unitários no front
dotnet test tests/moovefy.UnitTests/moovefy.UnitTests.csproj --logger "console;verbosity=normal"

Repositórios originais com os commits: 

Frontend: https://github.com/joaolucasMota/moovefy-portal
Backend: https://github.com/joaolucasMota/moovefy








# 🚀 Moovefy - Sistema de Gestão de Tarefas e Equipes

![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=next.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)

Sistema completo de gestão colaborativa de tarefas e equipes com arquitetura moderna, notificações em tempo real e autenticação segura.

## 📋 Visão Geral

Moovefy é uma plataforma full-stack enterprise-grade para gerenciamento de tarefas, equipes e projetos, construída com as melhores práticas de arquitetura de software.

### 🎯 Principais Recursos

- ✅ **Gestão de Tarefas** - CRUD completo com fluxo de status validado
- ✅ **Gestão de Equipes** - Organização de times e membros
- ✅ **Gestão de Projetos** - Agrupamento lógico de tarefas
- ✅ **Dashboard Interativo** - Métricas e gráficos em tempo real
- ✅ **Notificações Push** - SignalR para atualizações instantâneas
- ✅ **Autenticação SSO** - Keycloak com OAuth2/OIDC
- ✅ **Cache Distribuído** - Redis para alta performance
- ✅ **Rate Limiting** - Proteção contra abuso de API
- ✅ **UI Responsiva** - Mobile, tablet e desktop

## 🏗️ Arquitetura do Sistema

### Visão Geral da Infraestrutura

```mermaid
graph TB
    subgraph "Cliente"
        Browser["🌐 Navegador Web"]
    end
    
    subgraph "Frontend"
        Portal["moovefy-portal<br/>Next.js 15<br/>React 19<br/>TypeScript"]
    end
    
    subgraph "Autenticação"
        Keycloak["🔐 Keycloak<br/>OAuth2/OIDC<br/>JWT Tokens"]
    end
    
    subgraph "Backend"
        API["moovefy-api<br/>.NET 9<br/>FastEndpoints<br/>Clean Architecture"]
        SignalR["SignalR Hub<br/>Real-time<br/>WebSocket"]
    end
    
    subgraph "Dados"
        Postgres["🗄️ PostgreSQL 15<br/>Banco Principal"]
        Redis["⚡ Redis 7<br/>Cache + Rate Limit"]
    end
    
    Browser -->|HTTP/HTTPS| Portal
    Browser -->|OAuth Flow| Keycloak
    Portal -->|REST API| API
    Portal -->|WebSocket| SignalR
    Portal -->|Login/Logout| Keycloak
    API -->|Validate JWT| Keycloak
    API -->|Query/Command| Postgres
    API -->|Cache| Redis
    API -->|Rate Limit| Redis
    SignalR -->|Notifications| Portal
    
    style Portal fill:#0ea5e9
    style API fill:#8b5cf6
    style Keycloak fill:#f59e0b
    style Postgres fill:#3b82f6
    style Redis fill:#ef4444
```

### Clean Architecture - Backend

```mermaid
graph TB
    subgraph "Web Layer (Presentation)"
        Endpoints["FastEndpoints<br/>REPR Pattern"]
        Hubs["SignalR Hubs"]
        Auth["JWT Authentication"]
    end
    
    subgraph "UseCases Layer (Application)"
        Commands["Commands<br/>CreateTask<br/>UpdateTeam"]
        Queries["Queries<br/>ListTasks<br/>GetTeamById"]
        Handlers["MediatR Handlers<br/>CQRS"]
    end
    
    subgraph "Core Layer (Domain)"
        Entities["Entities<br/>Task, Team<br/>Notification"]
        Events["Domain Events<br/>TaskAssigned<br/>TeamMemberAdded"]
        Interfaces["Interfaces<br/>IRepository<br/>ICacheService"]
    end
    
    subgraph "Infrastructure Layer"
        Repos["EF Core<br/>Repositories"]
        Cache["Redis<br/>Cache Service"]
        Email["Email Service"]
        EventHandlers["Event Handlers"]
    end
    
    Endpoints --> Commands
    Endpoints --> Queries
    Commands --> Handlers
    Queries --> Handlers
    Handlers --> Entities
    Handlers --> Interfaces
    Entities -.->|raises| Events
    Events --> EventHandlers
    Interfaces -.->|implements| Repos
    Interfaces -.->|implements| Cache
    Interfaces -.->|implements| Email
    
    style Core fill:#10b981
    style UseCases fill:#3b82f6
    style Infrastructure fill:#f59e0b
    style Web fill:#8b5cf6
```

### Fluxo de Requisição (Exemplo: Criar Tarefa)

```mermaid
sequenceDiagram
    participant C as Cliente (Browser)
    participant P as Portal (Next.js)
    participant A as API Endpoint
    participant M as MediatR
    participant H as Command Handler
    participant R as Repository
    participant DB as PostgreSQL
    participant E as Event Handler
    participant S as SignalR Hub
    
    C->>P: Clica "Criar Tarefa"
    P->>A: POST /Tasks (+ JWT Token)
    A->>A: Valida JWT
    A->>M: Send(CreateTaskCommand)
    M->>H: Handle(CreateTaskCommand)
    H->>H: Valida priority
    H->>H: Cria TaskItem (entity)
    H->>R: AddAsync(task)
    R->>DB: INSERT INTO Tasks
    DB-->>R: Task saved (Id: 123)
    R-->>H: Task com Id
    H->>H: Dispara TaskAssignedEvent
    M->>E: Handle(TaskAssignedEvent)
    E->>R: AddAsync(Notification)
    R->>DB: INSERT INTO Notifications
    E->>S: SendNotificationToUserAsync
    S->>P: ReceiveNotification (WebSocket)
    P->>P: Incrementa badge vermelho 🔴
    H-->>M: Result.Success(taskId)
    M-->>A: Result
    A-->>P: 200 OK + TaskDTO
    P-->>C: Exibe toast "Tarefa criada!"
```

### Fluxo de Notificações Real-time

```mermaid
sequenceDiagram
    participant U1 as Usuário 1<br/>(Browser)
    participant U2 as Usuário 2<br/>(Browser)
    participant Portal as Frontend<br/>(Next.js)
    participant SignalR as SignalR Hub
    participant Context as NotificationContext
    participant Badge as NotificationBell
    
    Note over U1,Badge: Usuário 1 muda status de tarefa
    
    U1->>Portal: PUT /Tasks/123/Status
    Portal->>SignalR: Via HTTP/REST
    SignalR->>SignalR: Task updated
    SignalR->>SignalR: Dispara TaskStatusChangedEvent
    SignalR->>SignalR: Cria Notification
    
    Note over SignalR: SignalR envia via WebSocket
    
    SignalR-->>U2: SendAsync("ReceiveNotification")<br/>Group: user_2
    U2->>Context: useSignalR recebe notification
    Context->>Context: setUnreadCount(prev => prev + 1)
    Context->>Badge: unreadCount updated
    Badge->>Badge: Badge vermelho aparece 🔴
    Badge->>U2: Toast notification
    
    Note over U2: SEM F5! Atualização instantânea!
```
┌─────────────────────────────────────────────────────────────┐
│                    MOOVEFY SYSTEM                            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────┐       ┌──────────────────────────────┐
│   moovefy-portal    │◄──────┤         Services             │
│   (Next.js 15)      │       │                              │
│                     │       │  ┌────────────────────────┐  │
│  • Dashboard        │       │  │   moovefy-api          │  │
│  • Tarefas          │  HTTP │  │   (.NET 9)             │  │
│  • Equipes          │◄──────┤  │                        │  │
│  • Projetos         │       │  │  • FastEndpoints       │  │
│  • Notificações     │       │  │  • Clean Architecture  │  │
│                     │       │  │  • DDD + CQRS          │  │
│  • shadcn/ui        │SignalR│  │  • MediatR             │  │
│  • Tailwind CSS     │◄──────┤  └────────────────────────┘  │
│  • Keycloak Auth    │  WS   │                              │
└─────────────────────┘       │  ┌────────────────────────┐  │
                              │  │   PostgreSQL 15        │  │
                              │  │   (Database)           │  │
┌─────────────────────┐       │  └────────────────────────┘  │
│     Keycloak        │       │                              │
│  (Authentication)   │◄──────┤  ┌────────────────────────┐  │
│                     │       │  │   Redis 7              │  │
│  • OAuth2/OIDC      │       │  │   (Cache + Rate Limit) │  │
│  • JWT Tokens       │       │  └────────────────────────┘  │
│  • User Management  │       │                              │
└─────────────────────┘       └──────────────────────────────┘

### Arquitetura de Camadas (Backend)

```mermaid
graph LR
    subgraph "moovefy.Web"
        W1[FastEndpoints]
        W2[SignalR Hubs]
        W3[Auth Middleware]
    end
    
    subgraph "moovefy.UseCases"
        U1[Commands]
        U2[Queries]
        U3[Handlers]
    end
    
    subgraph "moovefy.Core"
        C1[Entities]
        C2[Domain Events]
        C3[Interfaces]
        C4[Specifications]
    end
    
    subgraph "moovefy.Infrastructure"
        I1[EF Core]
        I2[Redis Cache]
        I3[Email Service]
        I4[Event Handlers]
    end
    
    subgraph "Databases"
        DB1[(PostgreSQL)]
        DB2[(Redis)]
    end
    
    W1 --> U1
    W1 --> U2
    W2 --> U3
    U1 --> U3
    U2 --> U3
    U3 --> C1
    U3 --> C3
    C1 -.->|raises| C2
    C2 --> I4
    C3 -.->|implements| I1
    C3 -.->|implements| I2
    C3 -.->|implements| I3
    I1 --> DB1
    I2 --> DB2
    
    style "moovefy.Core" fill:#10b981
    style "moovefy.UseCases" fill:#3b82f6
    style "moovefy.Infrastructure" fill:#f59e0b
    style "moovefy.Web" fill:#8b5cf6
```

### Fluxo de Autenticação (Keycloak)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant P as Portal<br/>(Next.js)
    participant K as Keycloak<br/>(Auth Server)
    participant API as Backend API<br/>(.NET 9)
    participant DB as PostgreSQL
    
    U->>P: Acessa http://localhost:3000
    P->>P: AuthContext verifica token
    P->>P: Token inválido/inexistente
    P->>K: Redireciona para login<br/>http://localhost:8180
    K->>U: Exibe tela de login
    U->>K: Submete credenciais
    K->>K: Valida usuário
    K->>P: Redireciona com code
    P->>K: Troca code por tokens
    K-->>P: Access Token (JWT)<br/>Refresh Token
    P->>P: Armazena tokens<br/>AuthContext atualizado
    
    Note over P,API: Requisições subsequentes
    
    P->>API: GET /api/auth/me<br/>Header: Bearer {token}
    API->>API: Valida JWT
    API->>API: Extrai claims (sub, email, name)
    API->>DB: Busca/Cria usuário (UserSyncService)
    DB-->>API: User (Id: 1)
    API-->>P: {userId: 1, email: "...", name: "..."}
    P->>P: Atualiza AuthContext
    P->>U: Exibe dashboard
```

### Componentes Frontend (React)

```mermaid
graph TB
    subgraph "App Router (Pages)"
        Dashboard[📊 Dashboard]
        Tarefas[📝 Tarefas]
        Equipes[👥 Equipes]
        Projetos[📁 Projetos]
        Notificacoes[🔔 Notificações]
    end
    
    subgraph "Layout & Navigation"
        AppLayout[AppLayout]
        Sidebar[AppSidebar]
        Bell[NotificationBell]
    end
    
    subgraph "Contexts (Global State)"
        AuthCtx[AuthContext<br/>isAuthenticated<br/>user, login, logout]
        NotifCtx[NotificationContext<br/>unreadCount<br/>notifications<br/>markAsRead]
    end
    
    subgraph "Hooks"
        SignalR[useSignalR<br/>WebSocket connection<br/>auto-reconnect]
        Auth[useAuth<br/>authentication state]
    end
    
    subgraph "Services (API Layer)"
        TaskSvc[taskService]
        TeamSvc[teamService]
        NotifSvc[notificationService]
    end
    
    subgraph "Backend"
        API[REST API<br/>localhost:8080]
        Hub[SignalR Hub<br/>/notificationHub]
    end
    
    Dashboard --> AppLayout
    Tarefas --> AppLayout
    Equipes --> AppLayout
    Projetos --> AppLayout
    Notificacoes --> AppLayout
    
    AppLayout --> Sidebar
    AppLayout --> Bell
    AppLayout --> AuthCtx
    AppLayout --> NotifCtx
    
    Sidebar --> Auth
    Bell --> NotifCtx
    
    NotifCtx --> SignalR
    AuthCtx --> Auth
    
    TaskSvc --> API
    TeamSvc --> API
    NotifSvc --> API
    SignalR --> Hub
    
    Tarefas --> TaskSvc
    Equipes --> TeamSvc
    Notificacoes --> NotifSvc
    
    style AuthCtx fill:#f59e0b
    style NotifCtx fill:#ef4444
    style SignalR fill:#8b5cf6
```

## 🚀 Quick Start (5 minutos)

### Pré-requisitos

- **Docker Desktop** instalado e rodando
- **Git** instalado

### Iniciar Todo o Sistema

```bash
# 1. Clonar o repositório
git clone <repository-url>
cd github

# 2. Iniciar todos os serviços com Docker
docker-compose up -d --build

# 3. Aguardar ~2 minutos para inicialização completa
```

### Acessar a Aplicação

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| **Portal Web** | http://localhost:3000 | Ver usuários seed |
| **API (Swagger)** | http://localhost:8080/swagger | - |
| **Keycloak Admin** | http://localhost:8180/admin | admin / admin123 |
| **PostgreSQL** | localhost:5432 | moovefy_user / moovefy_password |
| **Redis** | localhost:6379 | - |

### Usuários de Teste (Seed Data)

Consulte `moovefy/src/moovefy.Infrastructure/Data/SeedData.cs` para ver os usuários pré-cadastrados no sistema.

## 📦 Estrutura do Repositório

```
github/
├── moovefy/                    # 🔧 Backend (.NET 9)
│   ├── src/
│   │   ├── moovefy.Core/       # Domínio (Entities, Events, Rules)
│   │   ├── moovefy.UseCases/   # Aplicação (Commands, Queries)
│   │   ├── moovefy.Infrastructure/  # Infraestrutura (EF Core, Redis)
│   │   └── moovefy.Web/        # API (FastEndpoints, SignalR)
│   ├── tests/                  # Testes (82 unitários + integração)
│   ├── docs/                   # Documentação técnica
│   ├── scripts/                # Scripts SQL e shell
│   └── README.md               # 📖 Documentação completa do backend
│
├── moovefy-portal/             # 🎨 Frontend (Next.js 15)
│   ├── src/
│   │   ├── app/                # Páginas (App Router)
│   │   ├── components/         # Componentes React
│   │   ├── contexts/           # React Contexts (Auth, Notifications)
│   │   ├── hooks/              # Custom Hooks (useSignalR, useAuth)
│   │   ├── services/           # API Services (Axios)
│   │   ├── types/              # TypeScript Interfaces
│   │   └── lib/                # Utils (API client, SignalR)
│   └── README.md               # 📖 Documentação completa do frontend
│
├── docker-compose.yml          # 🐳 Orquestração de containers
└── README.md                   # 📖 Este arquivo (visão geral)
```

## 🛠️ Stack Tecnológico Completo

### Backend (.NET 9)

| Camada | Tecnologias |
|--------|-------------|
| **Apresentação** | FastEndpoints, SignalR, Swagger |
| **Aplicação** | MediatR (CQRS), FluentValidation |
| **Domínio** | DDD, Domain Events, SmartEnums |
| **Infraestrutura** | EF Core, PostgreSQL, Redis |
| **Autenticação** | Keycloak, JWT Bearer |
| **Logging** | Serilog |
| **Testes** | xUnit, Shouldly, NSubstitute |

### Frontend (Next.js 15)

| Camada | Tecnologias |
|--------|-------------|
| **Framework** | Next.js 15, React 19 |
| **Linguagem** | TypeScript 5 |
| **UI** | shadcn/ui, Tailwind CSS v4 |
| **State** | React Context API |
| **Forms** | React Hook Form, Zod |
| **HTTP** | Axios |
| **Real-time** | SignalR Client |
| **Auth** | Keycloak React |

### Infraestrutura

| Serviço | Versão | Propósito |
|---------|--------|-----------|
| PostgreSQL | 15 | Banco de dados relacional |
| Redis | 7 | Cache distribuído + Rate limiting |
| Keycloak | 23.0 | Identity Provider (SSO) |
| Docker | Latest | Containerização |

## 🎓 Arquitetura e Padrões

### Backend: Clean Architecture + DDD

```
Core (Domain)
  ↑
UseCases (Application) ← CQRS com MediatR
  ↑
Infrastructure ← EF Core, Redis, Email
  ↑
Web ← FastEndpoints, SignalR
```

**Princípios Aplicados**:
- ✅ Dependency Inversion
- ✅ Single Responsibility
- ✅ Open/Closed
- ✅ Separation of Concerns

**Padrões**:
- Repository Pattern
- Specification Pattern
- Result Pattern (sem exceptions)
- Domain Events (Observer)
- REPR Pattern (Request-Endpoint-Response)

### Frontend: Component-Based Architecture

```
Pages (App Router)
  ↓
Contexts (Global State) ← Auth, Notifications
  ↓
Components ← UI + Business Logic
  ↓
Services ← API Abstraction (Axios)
  ↓
Types ← TypeScript DTOs
```

**Padrões**:
- Service Layer Pattern
- Context API (State Management)
- Custom Hooks (useSignalR, useAuth)
- Compound Components (shadcn/ui)

## 🔥 Funcionalidades em Destaque

### 1. Notificações em Tempo Real 🔔

**Problema Resolvido**: Badge de notificação atualiza **instantaneamente** quando uma nova notificação chega!

**Como Funciona**:
```
Backend (Task Status Changed)
  ↓
SignalR Hub envia → Group "user_1"
  ↓
Frontend recebe via WebSocket
  ↓
NotificationContext incrementa unreadCount
  ↓
Badge vermelho aparece SEM F5! 🎯
```

### 2. Cache Inteligente com Redis 🚀

**Performance**: Cache hit é **~100x mais rápido** que buscar no banco!

```csharp
// Primeira chamada: BD (lento)
GET /Teams → 50ms (database query)

// Segunda chamada: Cache (rápido!)
GET /Teams → 0.5ms (Redis cache) 💨
```

**Invalidação Automática**: Cache é limpo ao criar/atualizar equipes.

### 3. Autenticação Segura com Keycloak 🔐

- **OAuth 2.0 / OpenID Connect** (padrões da indústria)
- **JWT Tokens** com refresh automático
- **SSO** (Single Sign-On) - um login para todas as apps
- **Sincronização Automática**: Usuários Keycloak sincronizados com banco local

### 4. Rate Limiting 🛡️

Proteção contra abuso de API:
- **60 requisições/minuto** por IP
- **1000 requisições/hora** por IP
- Retorna **HTTP 429** quando limite excedido

## 📚 Documentação Detalhada

### Backend
📖 **[moovefy/README.md](moovefy/README.md)**
- Arquitetura Clean Architecture detalhada
- Decisões técnicas (DDD, CQRS, FastEndpoints)
- Todos os endpoints da API
- Regras de negócio implementadas
- Como rodar testes (82 testes unitários)
- Trade-offs de cada decisão

### Frontend
📖 **[moovefy-portal/README.md](moovefy-portal/README.md)**
- Arquitetura de componentes
- Decisões técnicas (Next.js, shadcn/ui, Keycloak)
- Sistema de notificações real-time explicado
- Fluxo de autenticação detalhado
- 30+ componentes shadcn/ui documentados
- Design system (cores, tipografia, responsividade)

### Documentação Adicional

- 📄 [Regras de Negócio](moovefy/docs/BUSINESS-RULES.md)
- 📄 [Eventos e Notificações](moovefy/docs/EVENTOS-NOTIFICACOES.md)
- 📄 [Dados de Seed](moovefy/docs/SEED-DATA.md)
- 📄 [Cobertura de Testes](moovefy/docs/CODE-COVERAGE.md)
- 📄 [ADR 001 - .NET DI Adoption](moovefy/docs/architecture-decisions/adr-001-dotnet-di-adoption.md)

## 🐳 Docker Compose

### Serviços Incluídos

O `docker-compose.yml` orquestra **6 serviços**:

1. **postgres** - Banco de dados (porta 5432)
2. **redis** - Cache e rate limiting (porta 6379)
3. **keycloak** - Autenticação SSO (porta 8180)
4. **keycloak-init** - Configuração automática do Keycloak
5. **moovefy-api** - Backend .NET (porta 8080)
6. **moovefy-portal** - Frontend Next.js (porta 3000)

### Comandos Úteis

```bash
# Iniciar todos os serviços
docker-compose up -d --build

# Ver logs
docker-compose logs -f

# Ver logs de um serviço específico
docker-compose logs -f moovefy-api
docker-compose logs -f moovefy-portal

# Parar todos os serviços
docker-compose down

# Parar e remover volumes (reset completo)
docker-compose down -v

# Rebuild apenas um serviço
docker-compose up -d --build moovefy-api

# Ver status dos containers
docker-compose ps
```

## 🧪 Testes

### Backend (82 Testes Unitários)

```bash
cd moovefy

# Todos os testes
dotnet test moovefy.sln

# Apenas unitários (rápido)
dotnet test tests/moovefy.UnitTests/moovefy.UnitTests.csproj

# Com cobertura de código
dotnet test --collect:"XPlat Code Coverage"
```

**Status Atual**: ✅ 82/82 testes passando

**Cobertura**:
- Handlers de Commands e Queries
- Regras de negócio de domínio (validações)
- Testes de cache (hit, miss, invalidation)
- Testes de notificações (MarkAsRead)
- Eventos de domínio

### Frontend (Planejado)

```bash
cd moovefy-portal

# Unit tests (Jest + React Testing Library)
npm run test

# E2E tests (Playwright)
npm run test:e2e

# Coverage
npm run test:coverage
```

## 📊 Regras de Negócio Implementadas

### Fluxo de Status de Tarefas

```
┌──────┐     ┌──────────────┐     ┌───────────┐     ┌───────────┐
│ Todo │────→│ In Progress  │────→│ In Review │────→│ Completed │
└──────┘     └──────────────┘     └───────────┘     └───────────┘
   │              │                     │
   │              │                     │
   ↓              ↓                     ↓
┌─────────────────────────────────────────────┐
│              Cancelled / Blocked             │
│         (permitido de qualquer estado)        │
└─────────────────────────────────────────────┘
```

**Validações**:
- ❌ Não pode ir de `Todo` direto para `Completed`
- ❌ Não pode retroceder de `Completed`
- ❌ Não pode retroceder de `InProgress` para `Todo`
- ✅ Pode cancelar ou bloquear de qualquer estado

### Notificações Automáticas

| Evento | Gatilho | Destinatário |
|--------|---------|--------------|
| **Tarefa Atribuída** | Criar tarefa | Responsável |
| **Status Alterado** | Mudar status | Responsável |
| **Tarefa Concluída** | Status → Completed | Toda a equipe |
| **Membro Adicionado** | Adicionar a equipe | Novo membro |

### Validações de Equipes

- ❌ Não pode deletar equipe com tarefas vinculadas
- ❌ Não pode adicionar mesmo membro duas vezes
- ✅ Owner pode gerenciar todos os membros

## 🔒 Segurança

### Autenticação e Autorização

- **Keycloak** como Identity Provider central
- **JWT Tokens** em todas as requisições
- **Token Validation** no backend (.NET JWT Bearer)
- **Claims Mapping**: sub (Keycloak ID), email, name
- **User Sync**: Sincronização automática Keycloak → Banco local

### Rate Limiting

Proteção contra ataques DDoS e abuso:
- **60 requisições/minuto** por IP
- **1000 requisições/hora** por IP
- **HTTP 429** (Too Many Requests) quando excedido

### CORS

Configurado para aceitar apenas origens conhecidas:
- http://localhost:3000 (desenvolvimento)
- http://moovefy-portal:3000 (Docker)

## ⚡ Performance

### Backend

- ✅ **Cache Redis**: Listas cacheadas por 5 minutos (teams_list)
- ✅ **EF Core Tracking**: Otimizado (AsNoTracking para queries)
- ✅ **Async/Await**: Operações assíncronas em todo o código
- ✅ **Connection Pooling**: PostgreSQL e Redis

### Frontend

- ✅ **Server Components**: Renderização no servidor (menos JS)
- ✅ **Code Splitting**: Lazy loading automático
- ✅ **Image Optimization**: Next.js Image component
- ✅ **Font Optimization**: Geist com font-display swap

## 🎯 Decisões Arquiteturais Principais

### 1. Clean Architecture no Backend

**Por quê?**
- ✅ Testabilidade sem dependências externas
- ✅ Regras de negócio isoladas e protegidas
- ✅ Fácil trocar infraestrutura (BD, cache, etc)

**Trade-off**: Mais arquivos e projetos, mas ganho em manutenibilidade.

### 2. Domain-Driven Design (DDD)

**Por quê?**
- ✅ Linguagem ubíqua (código fala a língua do negócio)
- ✅ Regras explícitas (`Task.ChangeStatus()` valida transições)
- ✅ Domain Events desacoplam notificações

**Trade-off**: Curva de aprendizado inicial, mas código mais expressivo.

### 3. CQRS com MediatR

**Por quê?**
- ✅ Separação read/write permite otimizações diferentes
- ✅ Handlers pequenos e focados (SRP)
- ✅ Pipelines para cross-cutting concerns

**Trade-off**: Mais classes, mas melhor organização.

### 4. Next.js 15 App Router

**Por quê?**
- ✅ Server Components (menos JS no cliente)
- ✅ Streaming SSR (UX melhor)
- ✅ Layouts aninhados (sidebar persistente)

**Trade-off**: Curva de aprendizado, mas é o futuro do Next.js.

### 5. shadcn/ui vs Material-UI

**Por quê?**
- ✅ Componentes no projeto (ownership total)
- ✅ Customização ilimitada
- ✅ Sem vendor lock-in

**Trade-off**: Atualização manual, mas total flexibilidade.

### 6. SignalR para Real-time

**Por quê?**
- ✅ Badge atualiza instantaneamente
- ✅ WebSocket com fallback automático
- ✅ Reconexão automática

**Trade-off**: Mais complexo que polling, mas UX infinitamente superior.

## 📈 Fluxo de Desenvolvimento

### Adicionar Nova Feature

#### Backend

```bash
# 1. Criar entidade em Core/
Core/NewAggregate/NewEntity.cs

# 2. Criar Command/Query em UseCases/
UseCases/New/Create/CreateNewCommand.cs
UseCases/New/Create/CreateNewCommandHandler.cs

# 3. Criar Endpoint em Web/
Web/New/Create.cs

# 4. Criar testes
tests/UnitTests/UseCases/New/CreateNewHandlerHandle.cs

# 5. Executar testes
dotnet test
```

#### Frontend

```bash
# 1. Criar tipo TypeScript
types/new.ts

# 2. Criar serviço de API
services/new.service.ts

# 3. Criar página
app/new/page.tsx

# 4. Criar formulário
components/forms/new-form-dialog.tsx

# 5. Testar no browser
npm run dev
```

## 🐛 Troubleshooting

### Backend não inicia

```bash
# Ver logs
docker-compose logs -f moovefy-api

# Verificar se PostgreSQL está healthy
docker-compose ps

# Rebuild limpo
docker-compose down -v
docker-compose up -d --build
```

### Frontend não conecta na API

1. Verifique se backend está rodando: http://localhost:8080/swagger
2. Verifique arquivo `.env.local`:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8080
   ```
3. Verifique CORS no backend (`ServiceConfigs.cs`)

### SignalR desconecta ao navegar

✅ **Resolvido**: Use `NotificationContext` (um único `useSignalR` no Provider)
❌ **Evite**: Múltiplas instâncias de `useSignalR` em páginas diferentes

### Badge de notificações não atualiza

1. Verifique console do navegador: deve aparecer logs `🔔 NotificationContext`
2. Verifique se `NotificationProvider` está no layout raiz
3. Verifique se backend envia para grupo correto: `user_{numericId}`

## 📖 Recursos de Aprendizado

### Clean Architecture
- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Ardalis CleanArchitecture Template](https://github.com/ardalis/CleanArchitecture)

### Domain-Driven Design
- [DDD Fundamentals (Pluralsight)](https://www.pluralsight.com/courses/fundamentals-domain-driven-design)
- [Domain-Driven Design - Eric Evans](https://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

### Next.js 15
- [Next.js Documentation](https://nextjs.org/docs)
- [App Router Migration Guide](https://nextjs.org/docs/app/building-your-application/upgrading/app-router-migration)

## 🤝 Contribuindo

1. **Fork** o repositório
2. **Crie** uma branch para sua feature (`git checkout -b feature/amazing-feature`)
3. **Commit** suas mudanças (`git commit -m 'feat: Add amazing feature'`)
4. **Push** para a branch (`git push origin feature/amazing-feature`)
5. **Abra** um Pull Request

### Convenções de Commit

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(backend): Adicionar cache Redis
fix(frontend): Corrigir badge de notificações
docs: Atualizar README
test: Adicionar testes para MarkAsRead
refactor: Melhorar UpdateTeamHandler
```

## 📄 Licença

Este projeto está sob a licença MIT. Veja [LICENSE](LICENSE) para detalhes.

## ✨ Features em Destaque

- 🎨 **UI Moderna**: Design minimalista preto/branco
- ⚡ **Real-time**: Notificações instantâneas via SignalR
- 🔐 **Seguro**: Keycloak SSO + JWT + Rate Limiting
- 🚀 **Performático**: Cache Redis + EF Core otimizado
- 📱 **Responsivo**: Mobile, tablet, desktop
- 🧪 **Testado**: 82 testes unitários
- 🏗️ **Arquitetura Sólida**: Clean Architecture + DDD
- 🔄 **Escalável**: Pronto para múltiplas instâncias

## 🎓 Contato e Suporte

Para dúvidas, sugestões ou suporte:
- 📧 Email: [seu-email@example.com]
- 🐛 Issues: [GitHub Issues](https://github.com/your-repo/issues)

---

**Desenvolvido com ❤️ usando Clean Architecture e as melhores práticas de engenharia de software.**

