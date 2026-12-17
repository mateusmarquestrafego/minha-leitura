# Minha leitura

App pessoal de leitura (PWA): livros, páginas lidas, metas mensais e anuais, estatísticas.

- Site estático no GitHub Pages, sem build.
- Dados no Supabase (mesmo projeto e usuário do app Fluxo; tabelas `leitura_livros` e `leitura_metas`, migração em `agenda-demandas/supabase/migrations/20261217100000_leitura.sql`).
- `config.js` tem só a URL e a chave anon (pública); a proteção vem das regras RLS.
