# User Login: Node.js + React + TypeScript + TypeORM

![Node.js](https://img.shields.io/badge/Node.js-16-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black)
![TypeORM](https://img.shields.io/badge/TypeORM-0.2-FE0803?logo=typeorm&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Aplicação **full stack** de **autenticação e autorização** com controle de acesso baseado em papéis (**RBAC: Role-Based Access Control**).

O back-end é uma API REST em **Node.js + Express + TypeScript** com **TypeORM** e **MySQL**, autenticação via **JWT** e senhas com hash **bcrypt**. O front-end, em **React + TypeScript**, tem login, rotas privadas e componentes que aparecem ou somem conforme os papéis do usuário logado. Todo o ambiente sobe com **Docker Compose**.

## Funcionalidades

- Cadastro de **permissões**, **papéis (roles)** e **usuários**.
- Associação **N:N** entre usuários ↔ papéis e papéis ↔ permissões.
- **Login** com geração de token **JWT** (validade de 1 dia).
- **Senhas criptografadas** com bcrypt.
- **Middleware de autorização** (`is([...roles])`) que protege as rotas conforme o papel do usuário.
- CRUD de **produtos** restrito ao papel `ROLE_ADMIN`.
- No front-end:
  - **Contexto de autenticação** (React Context API) com o token salvo no `localStorage`.
  - **Rotas privadas** que exigem login e papéis específicos.
  - **Componente de permissão** que mostra itens de menu só para quem tem o papel necessário.

## Arquitetura

```
┌───────────────────────┐   HTTP + JWT   ┌──────────────────────────┐    TypeORM    ┌─────────────┐
│ Front-end (React/TS)  │ ─────────────► │ API (Express/TS)         │ ────────────► │  MySQL 8.0  │
│ :3000                 │                │ :3001                    │               │  :3306      │
│ • AuthContext         │                │ • Controllers            │               └─────────────┘
│ • PrivateRoutes       │                │ • Repositories (TypeORM) │
│ • PermissionComponent │                │ • Middleware RBAC        │
└───────────────────────┘                └──────────────────────────┘
```

### Modelo de dados

```
users ──< users_roles >── roles ──< permissions_roles >── permissions

products
```

## Estrutura

```
.
├── docker-compose.yml          # Node (API), React e MySQL
├── backend
│   ├── ormconfig.json          # Configuração do TypeORM
│   ├── postman/                # Collection do Postman
│   └── src
│       ├── controllers/        # Auth, User, Role, Permission, Product
│       ├── database/migrations # Migrations do TypeORM
│       ├── middlewares/        # checkPermissions (RBAC)
│       ├── models/             # Entidades
│       ├── repositories/       # Repositórios customizados
│       ├── routes.ts
│       └── server.ts
└── frontend
    └── src
        ├── components/PermissionComponents
        ├── contexts/AuthContext.tsx
        ├── pages/              # Login, Dashboard, Product
        ├── routes/             # Rotas públicas e privadas
        └── services/ApiService.ts
```

## Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e Docker Compose

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoLucasXavier/user-login-node-react-ts-typeorm.git
cd user-login-node-react-ts-typeorm
```

### 2. Subir os containers

```bash
docker compose up -d
```

Na primeira execução as dependências do back-end e do front-end são instaladas dentro dos containers, então pode levar alguns minutos.

### 3. Rodar as migrations

```bash
docker exec -it node_8969dfee bash
npm run typeorm migration:run
```

### 4. Acessar

| Serviço   | URL                    |
| --------- | ---------------------- |
| Front-end | http://localhost:3000  |
| API       | http://localhost:3001  |
| MySQL     | `localhost:3306` (user: `user` / senha: `password`) |

### 5. Criar o primeiro usuário administrador

Use os endpoints abaixo na ordem: permissão → papel → usuário. Depois faça login no front-end com o usuário criado.

## Endpoints

Exemplos completos em [backend/src/api](backend/src/api) (VS Code REST Client) e na [collection do Postman](backend/postman).

| Método | Rota            | Autorização  | Descrição                              |
| ------ | --------------- | ------------ | -------------------------------------- |
| POST   | `/permissions`  | Pública      | Cadastra uma permissão                 |
| POST   | `/roles`        | Pública      | Cadastra um papel com permissões       |
| POST   | `/users`        | Pública      | Cadastra um usuário com papéis         |
| GET    | `/users/roles`  | Token JWT    | Lista os papéis do usuário logado      |
| POST   | `/login`        | Pública      | Autentica e retorna o token JWT        |
| POST   | `/product`      | `ROLE_ADMIN` | Cadastra um produto                    |
| GET    | `/product`      | `ROLE_ADMIN` | Lista os produtos                      |
| GET    | `/product/:id`  | `ROLE_ADMIN` | Busca um produto pelo ID               |

**1. Criar permissão**

```http
POST http://127.0.0.1:3001/permissions
Content-Type: application/json

{ "name": "EVERYTHING", "description": "Can everything" }
```

**2. Criar papel** (use o `id` da permissão retornada)

```http
POST http://127.0.0.1:3001/roles
Content-Type: application/json

{ "name": "ROLE_ADMIN", "description": "admin role", "permissions": ["<permission-id>"] }
```

**3. Criar usuário** (use o `id` do papel retornado)

```http
POST http://127.0.0.1:3001/users
Content-Type: application/json

{ "name": "John", "username": "john", "password": "f928264d", "roles": ["<role-id>"] }
```

**4. Login**

```http
POST http://127.0.0.1:3001/login
Content-Type: application/json

{ "username": "john", "password": "f928264d" }
```

**5. Rota protegida**

```http
GET http://127.0.0.1:3001/product
Authorization: Bearer <token>
```

## Tecnologias

**Back-end:** Node.js, Express, TypeScript, TypeORM, MySQL, JWT (jsonwebtoken), bcryptjs, CORS

**Front-end:** React 17, TypeScript, React Router, Context API, Axios

**Infra:** Docker, Docker Compose

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
