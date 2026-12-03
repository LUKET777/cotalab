# Fluxo de trabalho do CotaLab

Toda task do Jira vira uma branch, toda branch vira um Pull Request, e os três são ligados pela chave da task (ex.: `PP-8`).

## 1. Branch

- **Formato do nome:** `tipo/CHAVE-assunto`
- **Tipos que usamos** (os mesmos do Conventional Commits):
  - `feat`: funcionalidade nova
  - `fix`: correção de defeito
  - `docs`: documentação
  - `refactor`: mudança de código sem mudar o comportamento
  - `test`: testes
  - `chore`: configuração e manutenção
- **Regras do assunto:** minúsculas, palavras separadas por hífen, sem acento e sem espaço, 1 a 3 palavras. O assunto diz **o que** muda, não o verbo, porque o verbo já está no tipo.
- **A chave** é escrita exatamente como no Jira, em maiúsculas: `PP-8`, nunca `pp-8`.
- **Exemplos:**
  - `fix/PP-8-licenca-mit`
  - `docs/PP-9-fluxo-de-trabalho`
- **Sempre criar a partir da `main` atualizada e limpa:**
  ```bash
  git switch main
  git pull
  git status   # precisa estar "working tree clean"
  git switch -c tipo/CHAVE-assunto
  ```

## 2. Commit

- **Formato da mensagem:** `tipo: CHAVE verbo + o que mudou`, com espaços e acento normais.
- **Exemplo:** `fix: PP-8 adiciona o texto da licença MIT ao hub`
- Uma branch pode ter vários commits, cada um descrevendo a sua própria mudança.
- `git commit --amend` só pode ser usado em commit que **ainda não foi para o GitHub**.

## 3. Pull Request

- **Título:** `CHAVE · título do card no Jira`. Ex.: `PP-8 · Corrigir a licença MIT vazia no hub`
- **Descrição**, sempre com as 3 seções:
  1. **O que fiz:** o que estava errado ou faltando, e o que mudou
  2. **Como testar:** passos que qualquer pessoa repete, com o resultado esperado exato
  3. **Prints:** a prova de que funciona (antes e depois, quando fizer sentido)
- **Revisão:** o PR é revisado pelo mentor do projeto (Claude). Ajustes pedidos na revisão são novos commits **na mesma branch**; o PR se atualiza sozinho.
- **Merge:** feito pelo autor, só depois da aprovação.
- **Depois do merge:**
  1. Apagar a branch no GitHub (botão **Delete branch**)
  2. No computador:
     ```bash
     git switch main
     git pull
     git branch -d tipo/CHAVE-assunto
     ```

## 4. Quadro do Jira

| Coluna | Quando o card entra nela |
|---|---|
| A fazer | Task planejada, ninguém começou |
| Fazendo | A branch da task foi criada |
| TESTE QA | O PR está aberto, esperando revisão |
| FEITO | O PR foi aprovado e o merge foi feito |

- **Como ligar o PR ao card:** a integração GitHub ↔ Jira não está instalada, então a ligação é manual. A chave vai no nome da branch, nas mensagens de commit e no título do PR, e o link do PR é colado no card do Jira (comentário ou **Link da web**).

## Exemplo real

A correção da licença da PP-8 passou pelo fluxo completo:
branch `fix/PP-8-licenca-mit` → commit `fix: PP-8 adiciona o texto da licença MIT ao hub` → [PR #1](https://github.com/LUKET777/cotalab/pull/1) → revisão → merge → card em FEITO.