# Domínio do CotaLab

## Fundo de investimento
Um pote onde várias pessoas juntam dinheiro. Esse dinheiro é investido em ativos (ações, títulos, outros fundos), e cada investidor é dono de uma parte do pote. Quando o pote sobe ou cai, a porcentagem de cada investidor continua a mesma e só muda o valor em reais da parte de cada um.

## Gestor, administrador e custodiante
- **Gestor:** quem decide o que comprar e vender com o dinheiro do fundo.
- **Administrador:** registra as operações, calcula o PL e a cota todo dia e é o responsável legal pelo fundo.
- **Custodiante:** guarda os ativos do fundo.
- **Por que são separados:** ninguém controla tudo sozinho, assim ninguém esconde nada.

## PL (Patrimônio Líquido)
É quanto vale o pote inteiro hoje. Calcula-se somando todos os ativos (pelo preço de hoje) e o caixa, e tirando o que o fundo deve, como a taxa. Ele muda todo dia porque os preços dos ativos mudam no mercado, mesmo que o fundo não compre nem venda nada.

## Cota
É um pedaço igual do fundo, como as fatias de uma pizza. O valor da cota é calculado dividindo o PL pelo número total de cotas (ex.: 132.000 ÷ 120.000 = R$ 1,10). O valor de cada investidor é quantidade de cotas × valor da cota do dia. O número de cotas de um investidor só muda quando ele aplica ou resgata.

## Aplicação e resgate
- **Aplicação:** quando o investidor coloca dinheiro para comprar cotas. Ele recebe cotas calculando valor aplicado ÷ valor da cota.
- **Resgate:** quando o investidor retira o que está aplicado. Ele recebe dinheiro calculando quantidade de cotas resgatadas × valor da cota.
- Aplicação e resgate mudam o PL e o número de cotas, mas não mudam o valor da cota.

## Boleta
É o registro de uma operação de compra ou venda de ativos que o gestor manda fazer. Ela tem data, ativo, tipo de operação (compra ou venda), quantidade e preço. O valor financeiro é quantidade × preço.
Na compra, o caixa desce; na venda, o caixa sobe. Na hora da operação, o PL não muda, porque o fundo só troca dinheiro por ações (ou ações por dinheiro).
A boleta mexe com ações/ativos; quem mexe com cotas é a aplicação e o resgate.

## Marcação a mercado
É avaliar cada ativo do fundo pelo preço de mercado do dia, e não pelo preço que foi pago. Quem faz isso todo dia é o administrador. É obrigatória por justiça entre os cotistas: quem entra ou sai recebe o valor real do fundo. Um ganho ou uma perda aparece no PL mesmo sem vender nada.

## Premissas do CotaLab
- Sem taxas nem despesas: PL = ativos + caixa.
- A aplicação e o resgate usam a cota do próprio dia.

## Caso de teste (E1)
Fundo fictício com 1.000 ALFA3, 500 BETA4, 40 GAMA e R$ 10.000 de caixa. A Ana começa com 100.000 cotas a R$ 1,00. No Dia 3, o Diego aplica R$ 21.000. Planilha: `docs/planilha-dominio-v4.xlsx`.

| Dia | PL (R$) | Nº de cotas | Cota (R$) |
|---|---|---|---|
| 1 | 100.000 | 100.000 | 1,000000 |
| 2 | 101.000 | 100.000 | 1,010000 |
| 3 | 126.000 | 120.000 | 1,050000 |
| 4 | 132.000 | 120.000 | 1,100000 |
| 5 | 130.000 | 120.000 | 1,083333 |
