# Stack tecnológica — NoteFlow

## Tecnologias

| Tecnologia | Responsabilidade | Estado |
|---|---|---|
| Next.js 16.5 (App Router) | Framework principal | instalado |
| React 19.3 | UI | instalado |
| TypeScript 5 (strict) | Linguagem | instalado |
| Tailwind CSS 4.3 | Estilização (via regra Turbopack, não PostCSS) | instalado |
| Supabase | PostgreSQL gerido na cloud | a configurar |
| Prisma ORM | Modelos, consultas e migrações | a instalar |
| Zod | Validação de dados (formulários e Server Actions) | a instalar |

**Não** se utiliza Supabase Auth, Supabase client SDK nem qualquer outro mecanismo de autenticação na v1 — o Supabase serve apenas como fornecedor de PostgreSQL, acedido exclusivamente via Prisma.

## Configuração do Next.js relevante

Definida em `next.config.ts`:

- `cacheComponents: true` — modo Cache Components; condiciona a forma como se fazem leituras de dados, APIs dinâmicas e caching. Consultar `node_modules/next/dist/docs/` antes de escrever código de dados.
- `partialPrefetching: true`.
- Tailwind ligado por `turbopack.rules` com o loader `@tailwindcss/turbopack`; tokens de tema em `app/globals.css` (`@theme inline`).

## Base de dados (Supabase + Prisma)

- Credenciais apenas em variáveis de ambiente (`.env`, nunca commitado):
  - `DATABASE_URL` — ligação via pooler do Supabase (consultas da aplicação).
  - `DIRECT_URL` — ligação directa (migrações).
- Migrações geridas com `prisma migrate`; o schema Prisma é a fonte de verdade do modelo de dados.
- Um único cliente Prisma partilhado (singleton) para evitar múltiplas ligações em desenvolvimento.
- Confirmar na documentação da versão do Prisma instalada a forma actual de configurar datasource/URLs.

## Modelo de dados inicial

```
Note
  id          string (cuid/uuid)
  title       string
  content     text
  isFavorite  boolean  (default false)
  isArchived  boolean  (default false)
  categoryId  string?  -> Category
  createdAt   datetime (default now)
  updatedAt   datetime (auto)

Category
  id          string
  name        string (único)
  createdAt   datetime
  updatedAt   datetime
  notes       Note[]
```

Ao eliminar uma categoria, as notas associadas ficam sem categoria (`onDelete: SetNull`) — não são eliminadas.

## Convenções de arquitectura

- **Leitura de dados** em Server Components, chamando funções de acesso a dados num módulo dedicado (ex.: `lib/data/`), nunca Prisma directamente nos componentes de UI.
- **Mutações** através de Server Actions; todo o input é validado com Zod antes de chegar ao Prisma, e os erros de validação são devolvidos ao formulário.
- Schemas Zod partilhados entre validação do formulário (cliente) e da Server Action (servidor).
- Componentes cliente (`"use client"`) apenas onde há interactividade (formulários, pesquisa em tempo real, toggles).
- Componentes de UI reutilizáveis numa pasta própria (ex.: `components/`).
- Alias de importação `@/*` aponta para a raiz do repositório.
