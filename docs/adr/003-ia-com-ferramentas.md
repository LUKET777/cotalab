# ADR-003: a IA consulta ferramentas, não calcula o fundo

## Contexto
O assistente fala sobre dinheiro. Um número inventado é pior que nenhuma resposta.

## Decisão
O Claude só recebe dados por ferramentas que chamam os mesmos services da API. O fundo e o usuário são fixados pelo servidor. A leitura de nota em PDF devolve dados validados por schema, e só grava depois da confirmação humana.

## Consequências
- A resposta mostra os dados consultados, para conferência.
- O prompt pede que todo número venha das ferramentas, mas isso não é garantia: por isso há os evals (`evals/` na API).
- Há limite diário por usuário e registro de tokens e custo.
