# Fundações de dados SQLite

## Objectivo

Preparar a aplicação para persistir as notas e categorias num ficheiro SQLite local, mantendo Prisma como camada de acesso a dados e sem depender de PostgreSQL, Supabase ou serviços externos.

## Histórias de utilizador

- Como utilizador, quero que as minhas notas e categorias sejam guardadas localmente para continuarem disponíveis depois de reiniciar a aplicação.
- Como pessoa que desenvolve a aplicação, quero gerir o modelo e as migrações de dados através do Prisma sem configurar serviços externos.

## Requisitos

- SQLite é a única base de dados da aplicação.
- Prisma é a única camada de acesso à base de dados.
- A localização do ficheiro SQLite é configurável por variável de ambiente e não contém credenciais.
- O ficheiro de base de dados local não é incluído no controlo de versões.
- O modelo inicial inclui `Note` e `Category`, com os campos e a relação definidos em `specs/tech-stack.md`.
- Eliminar uma categoria mantém as notas associadas, removendo a sua categoria.
- Os dados existentes da interface mock continuam alinhados com o modelo persistente.

## Critérios de aceitação

- A aplicação consegue criar e aplicar uma migração SQLite a partir do schema Prisma.
- A camada de dados consegue ler e escrever notas e categorias no ficheiro SQLite configurado.
- Os dados persistem depois de reiniciar a aplicação.
- Não é necessária uma conta, serviço cloud, URL de PostgreSQL ou credencial para executar a aplicação.
- O lint e o build passam após a integração.

## Fora do âmbito

- Migrar dados de uma instalação PostgreSQL/Supabase existente.
- Sincronização ou alojamento cloud da base de dados.
- Implementar as operações CRUD das notas e categorias, que pertencem às fases seguintes.
