# CotaLab

Mini backoffice de um fundo de investimentos **fictício**: lança boletas, aplicações e resgates, marca a carteira a mercado, calcula PL e cota todo dia, compara com o CDI e tem um assistente de IA que explica por que a cota mudou.

![Dashboard](docs/img/dashboard.png)

## O problema

Uma gestora precisa saber quanto vale cada cota, todo dia, com precisão de centavos, mesmo quando uma operação é lançada com atraso ou um preço é corrigido.

## Arquitetura

```mermaid
flowchart LR
  W[React + TypeScript] -- REST e SSE --> A[FastAPI]
  A --> S[services: regras do fundo]
  S --> D[(PostgreSQL)]
  J[jobs de preço e CDI] --> S
  J --> E[brapi e Banco Central]
  A -- tool use --> C[API do Claude]
  C -. pede dados .-> S
```

| Repositório | Conteúdo |
|---|---|
| [cotalab-api](https://github.com/LUKET777/cotalab-api) | Back-end: Python, FastAPI, SQLAlchemy, PostgreSQL |
| [cotalab-web](https://github.com/LUKET777/cotalab-web) | Front-end: React, TypeScript, Vite |
| cotalab (este) | Documentação e Docker Compose |

## Como rodar com um comando

Precisa do Docker Desktop.

```bash
git clone https://github.com/LUKET777/cotalab
git clone https://github.com/LUKET777/cotalab-api
git clone https://github.com/LUKET777/cotalab-web
cd cotalab
cp .env.example .env   # preencha POSTGRES_PASSWORD e JWT_SEGREDO
docker compose up --build
```

Abra http://localhost:5173 e entre com `demo@cotalab.dev` e a senha de `DEMO_SENHA`. A documentação da API fica em http://localhost:8000/docs.

## Decisões

- [ADR-001: stack](docs/adr/001-stack.md)
- [ADR-002: recálculo da cota](docs/adr/002-recalculo-da-cota.md)
- [ADR-003: IA com ferramentas](docs/adr/003-ia-com-ferramentas.md)
- [Domínio](docs/dominio.md), [modelo de dados](docs/modelo-de-dados.md), [telas](docs/telas.md) e [recursos de IA](docs/genai.md)

## O que eu aprendi

_A preencher com as suas palavras, depois de seguir o [guia de estudo](docs/guia-de-estudo.md)._

## Como foi construído

Comecei escrevendo o back-end task a task, com o Claude como mentor (PP-7 a PP-19). Da PP-20 em diante, o código foi gerado com o Claude e revisado por mim.
