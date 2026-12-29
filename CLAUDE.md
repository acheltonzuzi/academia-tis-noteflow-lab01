# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projecto

**NoteFlow** — aplicação web de gestão de notas pessoais (criar, editar, categorizar, pesquisar, favoritos, arquivo, dashboard). v1 sem autenticação, um único espaço de dados. A documentação do produto e o texto da UI estão em português.

O projecto segue **Spec-Driven Development (SDD)**. As especificações em `specs/` são a fonte de verdade — ler antes de implementar:

- `specs/mission.md` — visão, público-alvo, âmbito da v1 e o que está fora do âmbito.
- `specs/tech-stack.md` — tecnologias, modelo de dados, convenções de arquitectura.
- `specs/roadmap.md` — fases e features por ordem de implementação.

## Fluxo SDD

1. Escolher o próximo item por fazer em `specs/roadmap.md`.
2. Criar `specs/features/NNN-nome-da-feature/` com:
   - `spec.md` — o quê e porquê: requisitos, histórias de utilizador, critérios de aceitação. Sem detalhes de implementação.
   - `plan.md` — como: ficheiros a criar/alterar, alterações ao schema Prisma, Server Actions, componentes, schemas Zod.
   - `tasks.md` — lista ordenada de tarefas pequenas e verificáveis (checkboxes).
3. Apresentar spec e plano ao utilizador para aprovação **antes** de escrever código.
4. Implementar tarefa a tarefa, marcando `tasks.md`; correr `npm run lint` e `npm run build`.
5. Validar contra os critérios de aceitação, marcar o item em `roadmap.md` como `[x]`.
6. Se a implementação divergir da spec, actualizar a spec — nunca deixar código e specs desalinhados. Funcionalidades fora de `mission.md` exigem actualizar primeiro a missão.

## Comandos

- `npm run dev` — servidor de desenvolvimento em http://localhost:3000 (Turbopack)
- `npm run build` — build de produção (serve também como verificação de tipos)
- `npm run start` — servir o build de produção
- `npm run lint` — ESLint (`eslint.config.mjs`: `eslint-config-next` core-web-vitals + typescript)

Ainda não há framework de testes configurado. Prisma, Zod e a ligação ao Supabase estão planeados mas ainda não instalados (Fase 2 do roadmap). Na **Fase 1 (só UI)** trabalha-se apenas com dados mock — não introduzir base de dados, Prisma nem Server Actions nessa fase.

## Next.js 16 — atenção

Versões: **Next.js 16.5 / React 19.3**, com breaking changes face a versões anteriores. Antes de escrever código Next.js, consultar `node_modules/next/dist/docs/` (`app/`, `architecture/`, `llms.txt`) e respeitar avisos de depreciação em vez de confiar em conhecimento prévio.

`next.config.ts` activa `cacheComponents` (afecta leitura de dados, APIs dinâmicas e caching), `partialPrefetching` e `experimental.agentFeedback` (ver `AGENTS.md`). O Tailwind v4 está ligado por uma regra Turbopack (`@tailwindcss/turbopack`), não por PostCSS; os tokens de tema estão em `app/globals.css` (`@theme inline`).

`AGENTS.md` é gerado e reposto pelo `next dev` — fazer commit dele em vez de o remover.

## Regras-chave de arquitectura

(Detalhe em `specs/tech-stack.md`.)

- Supabase é usado **apenas** como PostgreSQL, acedido exclusivamente via Prisma. Não usar Supabase Auth nem o SDK cliente do Supabase.
- Credenciais só em variáveis de ambiente (`DATABASE_URL` pooler, `DIRECT_URL` para migrações).
- Leituras em Server Components através de uma camada de acesso a dados; mutações via Server Actions com input validado por Zod.
- `"use client"` apenas onde há interactividade.
- Alias `@/*` aponta para a raiz do repositório; tipos de rota (ex.: `LayoutProps<"/">`) são gerados em `.next/types`.
