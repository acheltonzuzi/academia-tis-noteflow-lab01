# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projecto

**NoteFlow** — aplicação web de gestão de notas pessoais (criar, editar, categorizar, pesquisar, favoritos, arquivo, dashboard). v1 sem autenticação, um único espaço de dados. A documentação do produto e o texto da UI estão em português.

O projecto segue **Spec-Driven Development (SDD)**. As especificações em `specs/` são a fonte de verdade — ler antes de implementar:

- `specs/mission.md` — visão, público-alvo, âmbito da v1 e o que está fora do âmbito.
- `specs/tech-stack.md` — tecnologias, modelo de dados, convenções de arquitectura.
- `specs/roadmap.md` — fases e features por ordem de implementação.

## Referência de design

**`public/main-ui.png` é a base visual obrigatória da UI.** Abrir e analisar a imagem antes de criar ou alterar qualquer página ou componente; o resultado deve ser visualmente fiel a ela.

O que a imagem define:

- **Layout em três colunas** dentro de um contentor de cantos arredondados sobre fundo cinza claro:
  1. **Sidebar** (esquerda): pesquisa ("Search notes..."), lista de secções com ícone de linha + menu `...`, item activo destacado com fundo branco; no fundo, "Add new folder" e "Settings".
  2. **Lista de notas** (centro): título grande ("My Notes"), botão "Add new note" no topo, cartões com data em maiúsculas pequenas (ex.: `20 APR`), título, excerto de 2 linhas truncado e chips de tags (`+2 more` quando excedem); cartão seleccionado com fundo mais escuro.
  3. **Painel da nota** (direita): breadcrumb (`My Notes > título`) com menu `...`, título grande a negrito, metadados em grelha rótulo/valor (Last Modified, Tags com chips + "Add new tag"), separador e conteúdo.
- **Estilo**: minimalista, quase monocromático (brancos, cinzas, texto escuro), sem cores de destaque; tipografia sans-serif limpa; ícones de linha finos; cantos arredondados; separação por tons de fundo em vez de bordas fortes e sombras.
- **Responsivo**: em ecrãs pequenos as colunas colapsam (sidebar em drawer, lista e painel em navegação sequencial).

Adaptações ao âmbito da v1 (`specs/mission.md` prevalece sobre a imagem):

- Textos da UI em **português** ("As minhas notas", "Pesquisar notas...", "Nova nota", etc.).
- **Sem perfil de utilizador** nem "Created by" (não há autenticação) — substituir o topo da sidebar pelo nome/logótipo do NoteFlow.
- As secções da sidebar mapeiam para as vistas da v1: Dashboard, Todas as notas, Favoritas, Arquivadas e a lista de **categorias**; "Add new folder" → "Nova categoria".
- Os chips de tags representam a **categoria** da nota (uma por nota na v1).
- Mostrar "Criada em" e "Última actualização" nos metadados.
- A barra de formatação rich-text e as imagens embebidas **não** fazem parte da v1 (conteúdo em texto; anexos fora de âmbito) — não implementar.
- Acções da nota (favorita, arquivar, eliminar) ficam no menu `...` do painel.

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

Ainda não há framework de testes configurado. Prisma, Zod e a ligação ao SQLite estão planeados mas ainda não instalados (Fase 2 do roadmap). Na **Fase 1 (só UI)** trabalha-se apenas com dados mock — não introduzir base de dados, Prisma nem Server Actions nessa fase.

## Next.js 16 — atenção

Versões: **Next.js 16.5 / React 19.3**, com breaking changes face a versões anteriores. Antes de escrever código Next.js, consultar `node_modules/next/dist/docs/` (`app/`, `architecture/`, `llms.txt`) e respeitar avisos de depreciação em vez de confiar em conhecimento prévio.

`next.config.ts` activa `cacheComponents` (afecta leitura de dados, APIs dinâmicas e caching), `partialPrefetching` e `experimental.agentFeedback` (ver `AGENTS.md`). O Tailwind v4 está ligado por uma regra Turbopack (`@tailwindcss/turbopack`), não por PostCSS; os tokens de tema estão em `app/globals.css` (`@theme inline`).

`AGENTS.md` é gerado e reposto pelo `next dev` — fazer commit dele em vez de o remover.

## Regras-chave de arquitectura

(Detalhe em `specs/tech-stack.md`.)

- A base de dados é **SQLite**, num ficheiro local, acedida exclusivamente via Prisma. Não usar PostgreSQL, Supabase nem outros serviços de base de dados na cloud.
- O caminho do ficheiro SQLite é configurado em `DATABASE_URL` (`.env`, nunca commitado); não são necessárias credenciais. Os ficheiros da base de dados também não são commitados.
- Leituras em Server Components através de uma camada de acesso a dados; mutações via Server Actions com input validado por Zod.
- `"use client"` apenas onde há interactividade.
- Alias `@/*` aponta para a raiz do repositório; tipos de rota (ex.: `LayoutProps<"/">`) são gerados em `.next/types`.
