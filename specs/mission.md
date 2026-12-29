# Missão — NoteFlow

## Visão

O NoteFlow é uma aplicação web de gestão de notas pessoais que permite ao utilizador registar, organizar, pesquisar e acompanhar as suas ideias e informações importantes num único espaço, com uma experiência simples, intuitiva e moderna e sem a complexidade das ferramentas tradicionais de produtividade.

## Objectivo

Gerir notas pessoais de forma eficiente, com ferramentas para criação, edição, organização por categorias, pesquisa, favoritos e arquivo.

## Público-alvo

Utilizadores individuais que precisam de um espaço digital para:

- Registar ideias e pensamentos.
- Guardar informações importantes.
- Organizar apontamentos.
- Criar listas e pequenos registos.
- Consultar e actualizar notas sempre que necessário.

## Modelo de utilização (v1)

- Aplicação pessoal, **sem autenticação**.
- Um único espaço de dados, sem partilha nem colaboração.

## Âmbito da v1

### Gestão de notas
- Criar notas com título e conteúdo; consultar, editar e eliminar.
- Guardar automaticamente ou através de uma acção explícita de guardar.
- Registar data de criação e da última actualização.

### Organização
- Criar, editar e eliminar categorias; associar notas a categorias.
- Marcar/desmarcar notas como favoritas.
- Arquivar e restaurar notas.

### Pesquisa
- Pesquisar por título e por conteúdo.
- Filtrar por categoria e por favoritas.
- Consultar notas arquivadas.

### Dashboard
- Totais de notas, favoritas e arquivadas.
- Categorias disponíveis.
- Notas criadas ou actualizadas recentemente.
- Acesso rápido à criação de uma nova nota.

## Princípios de experiência

- Interface minimalista, moderna e funcional.
- Responsiva (desktop, tablet, mobile).
- Navegação simples, hierarquia visual clara, tipografia legível.
- Componentes reutilizáveis e experiência consistente entre páginas.
- Feedback visual para as operações realizadas.
- Estados de carregamento, erro e ausência de conteúdo em todas as vistas.
- Referência visual: `public/main-ui.png` (layout em três colunas: sidebar, lista de notas, painel da nota).

## Fora do âmbito (versões futuras)

- Autenticação, gestão de contas e múltiplos utilizadores.
- Partilha de notas e colaboração em tempo real.
- Sincronização entre dispositivos com contas individuais.
- Assistente de inteligência artificial.
- Aplicação mobile nativa.
- Anexos e carregamento de ficheiros.

## Critério de sucesso

Uma aplicação web funcional, responsiva e intuitiva que centraliza a gestão de notas pessoais, com arquitectura organizada, código de fácil manutenção, persistência no Supabase (PostgreSQL) e acesso a dados através do Prisma ORM.
