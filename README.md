# fullstack-challenge

Projeto de estudo full stack: um CRUD de **desenvolvedores** e **níveis**, com API em Node.js e interface em React.

Cada desenvolvedor tem nome, sexo, data de nascimento, idade, hobby e um nível. Não é possível apagar um nível que ainda tenha desenvolvedores ligados a ele.

## Estrutura

- `backend/`: API REST em Node.js, Express e TypeScript, com Prisma e PostgreSQL. O código é dividido em controllers, services e DTOs.
- `frontend/`: interface em React, TypeScript e Vite, com Tailwind CSS e componentes do shadcn/ui (Radix). Tem testes em Vitest e Testing Library.

## Rotas da API

| Recurso | Rotas |
|---|---|
| Níveis | `GET /niveis`, `GET /niveis/:id`, `POST /niveis`, `PUT /niveis/:id`, `DELETE /niveis/:id` |
| Desenvolvedores | `GET /desenvolvedores`, `GET /desenvolvedores/:id`, `POST /desenvolvedores`, `PUT /desenvolvedores/:id`, `DELETE /desenvolvedores/:id` |

## Como rodar

### Back-end

Precisa do PostgreSQL rodando na porta 5432.

1. Entre em `backend/` e crie o arquivo `.env`:

   ```
   DATABASE_URL="postgresql://postgres:postgres@localhost:5432/devs?schema=public"
   ```

2. Instale as dependências, crie as tabelas e inicie:

   ```bash
   npm install
   npx prisma migrate dev
   npm run dev
   ```

A API sobe em `http://localhost:3333`.

### Front-end

Com o back-end rodando, em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

### Testes do front-end

```bash
npm run test
```
