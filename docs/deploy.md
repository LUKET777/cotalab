# Publicar (PP-37)

Os passos abaixo usam as suas contas e ainda não foram executados.

1. **Banco:** crie um PostgreSQL em um serviço gerenciado (Neon, Supabase ou Render).
2. **API:** crie um serviço Docker apontando para `cotalab-api`, com as variáveis `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `JWT_SEGREDO`, `CORS_ORIGENS` (endereço do front) e, se quiser IA, `ANTHROPIC_API_KEY`.
3. **Dados de demonstração:** com o `.env` apontando para o banco publicado, rode uma vez `alembic upgrade head` e `python -m app.seed`.
4. **Front:** publique `cotalab-web` como site estático (`npm run build`, pasta `dist`), com `VITE_API_URL` e uma regra que sirva `index.html` em qualquer rota.
5. Coloque o endereço no README.

Antes de divulgar o link: o usuário de demonstração é compartilhado, qualquer pessoa pode criar conta e alterar ativos e preços. Se ligar a chave da IA, defina também um limite de gasto no console da Anthropic.
