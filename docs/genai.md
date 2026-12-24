# Recursos da API do Claude usados no CotaLab

Exemplos executáveis em `estudo/api_claude.py` (repositório cotalab-api).

| Recurso | O que faz | Onde aparece |
|---|---|---|
| Mensagens | Envia a conversa e recebe a resposta; a API não guarda memória entre chamadas | todos |
| System prompt | Instruções que valem para a conversa toda | regras do assistente |
| Tool use | O modelo pede uma função; o nosso código executa e devolve o resultado | assistente |
| Structured outputs | A resposta segue um schema Pydantic | leitura da nota em PDF |
| Streaming | A resposta chega em pedaços | chat no dashboard |
| Custo por token | Entrada e saída têm preços diferentes por milhão de tokens | tabela `uso_ia` |

**Exemplo de custo:** com US$ 2 por milhão na entrada e US$ 10 na saída, uma pergunta com 2.000 tokens de entrada e 200 de saída custa US$ 0,006. Confira os preços atuais na [página oficial](https://platform.claude.com/docs/en/about-claude/pricing).
