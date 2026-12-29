# NoteFlow

Aplicação web de gestão de notas pessoais: criar, editar, organizar por categorias, pesquisar, marcar como favoritas e arquivar notas, num único espaço simples e moderno.

![Interface de referência do NoteFlow](public/main-ui.png)

> A imagem acima é a referência de design da interface (layout em três colunas: sidebar, lista de notas e painel da nota).

## Funcionalidades (v1)

- **Notas** — criar, consultar, editar e eliminar, com data de criação e da última actualização.
- **Categorias** — criar, editar, eliminar e associar notas a categorias.
- **Favoritos e arquivo** — marcar notas como favoritas, arquivar e restaurar.
- **Pesquisa** — por título e conteúdo, com filtros por categoria e favoritas.
- **Dashboard** — totais de notas, favoritas e arquivadas, categorias e notas recentes.

A v1 é uma aplicação pessoal **sem autenticação**. Partilha, colaboração, múltiplos utilizadores, anexos e IA ficam para versões futuras.

## Stack

| Tecnologia | Função |
|---|---|
| [Next.js 16](https://nextjs.org) (App Router) + React 19 | Framework |
| TypeScript | Linguagem |
| Tailwind CSS 4 | Estilização |
| Supabase (PostgreSQL) | Base de dados *(planeado)* |
| Prisma ORM | Acesso a dados e migrações *(planeado)* |
| Zod | Validação *(planeado)* |

## Estado do projecto

Em desenvolvimento — **Fase 1: Interface**. Nesta fase a UI é construída com dados mock; a ligação à base de dados chega na Fase 2. Ver o [roadmap](specs/roadmap.md).

## Começar

Requisitos: Node.js e npm.

```bash
npm install
npm run dev
```

Abrir [http://localhost:3000](http://localhost:3000).

### Scripts

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento (Turbopack) |
| `npm run build` | Build de produção |
| `npm run start` | Servir o build de produção |
| `npm run lint` | ESLint |

## Desenvolvimento orientado por especificações (SDD)

O projecto segue Spec-Driven Development. As especificações em [`specs/`](specs/) são a fonte de verdade:

- [`mission.md`](specs/mission.md) — visão, público-alvo e âmbito.
- [`tech-stack.md`](specs/tech-stack.md) — tecnologias, modelo de dados e convenções de arquitectura.
- [`roadmap.md`](specs/roadmap.md) — fases e features.

Cada feature do roadmap tem a sua pasta em `specs/features/NNN-nome/` com `spec.md` (o quê e porquê), `plan.md` (como) e `tasks.md` (tarefas). O fluxo completo está descrito no [`CLAUDE.md`](CLAUDE.md).
