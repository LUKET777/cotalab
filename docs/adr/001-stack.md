# ADR-001: Escolha da stack

## Contexto
O CotaLab é um mini backoffice de um fundo de investimentos fictício.
- Registra boletas, aplicações, resgates e preços diários dos ativos.
- Calcula todo dia a marcação a mercado, o PL e a cota.
- Um erro no cálculo da cota afeta o dinheiro do cotista.
- Os dados são ligados entre si: uma boleta pertence a um fundo e a um ativo.

## Decisão
- **React + TypeScript** no front, em vez de JavaScript puro, para montar a tela em componentes e apontar erros de tipo durante o desenvolvimento.
- **FastAPI** (Python) na API, em vez de Django, por ser menor, validar a entrada pelos tipos declarados e gerar a documentação.
- **PostgreSQL** como banco, em vez de um banco de documentos como o MongoDB, para garantir relações e unicidade no próprio banco.
- **Decimal** no Python e **NUMERIC** no banco, em vez de float, porque o float binário não representa exatamente valores como 0,1.

## Consequências
**React + TypeScript**
- (+) Componentes reutilizáveis e erros de tipo vistos antes de executar.
- (-) Exige compilação e manutenção dos tipos, que não validam dados em execução.

**FastAPI**
- (+) Validação de entrada e documentação em `/docs`.
- (-) Traz menos coisas prontas que o Django, como painel admin e autenticação completa.

**PostgreSQL**
- (+) Chaves estrangeiras e únicas barram dados incoerentes.
- (-) Mudanças de estrutura exigem migração.

**Decimal e NUMERIC**
- (+) Valores decimais exatos, sem os resíduos binários do float.
- (-) Cálculos mais lentos; ainda é preciso definir as regras de arredondamento.