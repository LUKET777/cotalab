# Guia de estudo: entender o CotaLab de ponta a ponta

Três sessões de umas 2 horas. Não siga adiante sem conseguir explicar a anterior em voz alta.

## Sessão 1: usar o sistema

1. Suba tudo com `docker compose up --build`.
2. No **Fundo Planilha**, abra o Histórico e confira os 5 dias contra `planilha-dominio-v4.xlsx`.
3. Lance uma venda de 100 ALFA3 a R$ 30 com data de 10/12/2026. Antes de olhar, calcule: quanto muda o PL desse dia? (O preço de mercado era 26.)
4. Crie um fundo seu: aplicação, compra, preço, resgate.

## Sessão 2: seguir uma boleta da tela até o banco

| Passo | Arquivo | Pergunta para responder |
|---|---|---|
| 1 | web `features/boletas/FormularioBoleta.tsx` e `esquema.ts` | Onde o "24,50" vira "24.50"? |
| 2 | web `api/consultas.ts` (`useGravar`) | Por que o dashboard atualiza sozinho? |
| 3 | api `routers/boleta.py` | Quem descobre o usuário logado? |
| 4 | api `services/boleta.py` | Por que o `rollback`? O que é gravado se a segunda boleta do lote falhar? |
| 5 | api `services/cota.py` | Por que a cota é calculada antes de o dinheiro entrar? |
| 6 | api `repositories/fundo.py` | O que o `FOR UPDATE` evita? |

Coloque um `print` no `recalcular` e veja os dias sendo processados.

## Sessão 3: mudar você mesmo

Escreva sem pedir o código à IA. Use-a só para tirar dúvidas.

1. **Fácil:** mostre no dashboard a rentabilidade do dia.
2. **Média:** `DELETE /boletas/{id}`, recalculando a cota e impedindo posição negativa. Com teste.
3. **Desafio:** bloqueie compra sem caixa suficiente (hoje o caixa pode ficar negativo). Quais testes quebram, e por quê?

## Para a entrevista (PP-47)

| Pergunta | Ponto central da resposta |
|---|---|
| Por que `Decimal` e `NUMERIC`? | float não representa 0,1 com exatidão |
| Como trata uma boleta atrasada? | recalcula da data dela em diante, em uma transação |
| Como a IA não inventa número? | ferramentas, dados à mostra e evals; e o que isso **não** garante |
| Um usuário vê o fundo de outro? | o service confere o dono e responde 404 |
| O que você faria diferente? | limitações no README da API |

**Problema difícil no formato STAR:** use o resgate total. O valor em reais, com 2 casas, não fecha exatamente a quantidade de cotas, com 8 casas. A solução foi tratar diferença menor que um centavo como resgate total.
