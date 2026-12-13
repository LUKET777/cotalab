# Modelo de dados do CotaLab

```mermaid
erDiagram
    fundo {
        int id PK
        string nome
    }
    ativo {
        int id PK
        string ticker UK
        string nome
        string tipo
    }
    boleta {
        int id PK
        int fundo_id FK
        int ativo_id FK
        date data
        string tipo "COMPRA ou VENDA"
        numeric quantidade "NUMERIC(18,8)"
        numeric preco "NUMERIC(18,8)"
    }
    preco_diario {
        int id PK
        int ativo_id FK
        date data
        numeric preco "NUMERIC(18,8)"
    }
    movimentacao_cotista {
        int id PK
        int fundo_id FK
        string cotista
        date data
        string tipo "APLICACAO ou RESGATE"
        numeric valor "NUMERIC(18,2)"
        numeric quantidade_cotas "NUMERIC(18,8)"
    }
    cota_diaria {
        int id PK
        int fundo_id FK
        date data
        numeric pl "NUMERIC(18,2)"
        numeric valor_cota "NUMERIC(18,8)"
    }
    fundo ||--o{ boleta : "registra"
    ativo ||--o{ boleta : "é negociado em"
    ativo ||--o{ preco_diario : "tem"
    fundo ||--o{ movimentacao_cotista : "recebe"
    fundo ||--o{ cota_diaria : "tem"
```

## Chaves únicas

- `ativo`: (`ticker`)
- `preco_diario`: (`ativo_id`, `data`)
- `cota_diaria`: (`fundo_id`, `data`)

## Por que NUMERIC e não float

O float guarda números em binário e não representa vários decimais com exatidão
(0.1 + 0.2 resulta em 0.30000000000000004). Em um fundo, esse erro afetaria
o PL, a cota e as comparações de valores. O NUMERIC guarda o valor decimal
exato, com a precisão definida em cada coluna.