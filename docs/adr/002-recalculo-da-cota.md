# ADR-002: recalcular a cota a partir da data alterada

## Contexto
Boletas, aplicações e preços podem chegar atrasados ou ser corrigidos. A cota de um dia depende dos dias anteriores.

## Decisão
Ao gravar qualquer um deles, apagar e refazer `cota_diaria` da data alterada em diante, na mesma transação, com a linha do fundo travada (`SELECT ... FOR UPDATE`).

## Consequências
- O resultado é sempre igual ao de calcular tudo de novo, e uma regra quebrada desfaz a operação inteira.
- Aplicações e resgates antigos podem ter a quantidade de cotas recalculada quando um preço é corrigido.
- O tempo da requisição cresce com o histórico. Se crescer demais, o recálculo vai para uma fila.
