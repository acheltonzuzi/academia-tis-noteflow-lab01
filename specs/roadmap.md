# Roadmap — NoteFlow

Cada fase é implementada como uma ou mais features com especificação própria em `specs/features/` (ver fluxo SDD no `CLAUDE.md`). Marcar `[x]` quando a feature estiver implementada e validada.

## Fase 1 — Interface (UI)

Foco exclusivo na interface: todas as páginas e componentes construídos com **dados mock** (estáticos, em memória), sem base de dados, Prisma, Supabase nem Server Actions. O objectivo é validar o design, a navegação e a experiência antes de ligar a persistência.

**Base de design:** `public/main-ui.png` — layout em três colunas (sidebar, lista de notas, painel da nota), estilo minimalista e monocromático. Ver a secção "Referência de design" no `CLAUDE.md` para os detalhes e as adaptações ao âmbito da v1.

- [ ] Layout base: navegação (sidebar/header), metadados da aplicação, tema (cores, tipografia, modo claro/escuro).
- [ ] Componentes de UI reutilizáveis: botão, input, textarea, card, badge, modal/diálogo de confirmação, toast/feedback.
- [ ] Estados de UI: vazio, carregamento (skeleton) e erro.
- [ ] Dados mock tipados (`Note`, `Category`) alinhados com o modelo de `tech-stack.md`, num único módulo fácil de substituir.
- [ ] Dashboard: totais, categorias, notas recentes, acesso rápido a "Nova nota".
- [ ] Listagem de notas com cartões, indicação de favorita e categoria.
- [ ] Página de criar/editar nota (formulário título + conteúdo, selecção de categoria, datas).
- [ ] Vista de detalhe da nota com acções (editar, eliminar, favorita, arquivar).
- [ ] Vista de notas arquivadas e de favoritas.
- [ ] Gestão de categorias (listar, criar, editar, eliminar).
- [ ] Barra de pesquisa e filtros (categoria, favoritas) — apenas visual/interacção sobre os dados mock.
- [ ] Responsividade (mobile, tablet, desktop) e revisão de acessibilidade básica.

## Fase 2 — Fundações de dados
- [ ] Instalar e configurar Prisma, Zod e ligação ao Supabase (`DATABASE_URL`, `DIRECT_URL`, `.env.example`).
- [ ] Schema Prisma inicial (`Note`, `Category`) e primeira migração.
- [ ] Cliente Prisma singleton e camada de acesso a dados que substitui os dados mock.

## Fase 3 — Gestão de notas (CRUD)
- [ ] Listar notas a partir da base de dados.
- [ ] Criar nota com validação Zod (Server Action).
- [ ] Ver e editar nota (guardar explícito ou automático).
- [ ] Eliminar nota com confirmação.
- [ ] Datas de criação e última actualização persistidas.

## Fase 4 — Categorias
- [ ] CRUD de categorias persistido.
- [ ] Associar/alterar a categoria de uma nota.
- [ ] Eliminar categoria sem eliminar as notas associadas.

## Fase 5 — Favoritos e arquivo
- [ ] Marcar/desmarcar favorita.
- [ ] Arquivar e restaurar nota.
- [ ] Notas arquivadas excluídas da listagem principal.

## Fase 6 — Pesquisa, filtros e dashboard
- [ ] Pesquisa por título e conteúdo na base de dados.
- [ ] Filtros por categoria e favoritas, com estado reflectido no URL (search params).
- [ ] Dashboard com totais e notas recentes reais.

## Fase 7 — Polimento final
- [ ] Feedback visual consistente em todas as operações reais.
- [ ] Revisão final de estados de carregamento/erro/vazio com dados reais.
- [ ] Revisão de desempenho e acessibilidade.

## Futuro (fora da v1)
Autenticação e múltiplos utilizadores, partilha e colaboração, sincronização entre dispositivos, assistente de IA, app mobile nativa, anexos — ver `mission.md`.
