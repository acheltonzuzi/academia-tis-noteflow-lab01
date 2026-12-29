# Plano — Fundações de dados SQLite

## Ficheiros a criar/alterar

- `package.json` e `package-lock.json`: adicionar Prisma, o respectivo cliente e Zod conforme a versão compatível escolhida.
- `prisma/schema.prisma` e configuração Prisma necessária: definir provider SQLite e os modelos `Note` e `Category`.
- `.env.example` e `.gitignore`: documentar o caminho local da base de dados e excluir ficheiros SQLite gerados.
- `lib/db.ts`: criar o cliente Prisma singleton seguindo a documentação da versão instalada.
- `lib/data/`: criar a camada inicial de acesso a notas e categorias, sem chamadas Prisma directas nos componentes.
- `specs/tech-stack.md`, `specs/roadmap.md` e `README.md`: manter documentação consistente com a implementação.

## Abordagem

1. Consultar a documentação da versão de Prisma escolhida, incluindo configuração actual de SQLite, datasource, migrações e singleton.
2. Instalar Prisma, o cliente e Zod; configurar SQLite local sem qualquer integração Supabase/PostgreSQL.
3. Implementar os modelos e a relação opcional `Note` → `Category`, com eliminação da categoria a definir a relação da nota como nula.
4. Gerar e aplicar a migração inicial num ficheiro SQLite local.
5. Implementar cliente singleton e funções de leitura/escrita na camada de dados.
6. Validar persistência, lint e build; actualizar o estado da roadmap de acordo com o resultado.

## Decisões de implementação a confirmar na documentação instalada

- Sintaxe e localização da configuração do datasource na versão actual de Prisma.
- Caminho relativo recomendado para o ficheiro SQLite no ambiente de desenvolvimento.
- Se a versão seleccionada necessita de um driver adapter para SQLite.
