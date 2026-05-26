# CT02 — Cadastro de idoso: campos obrigatórios em branco

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Controle de Falha
**Integrante:** Leticia
**Modo de falha relacionado:** F7 — Campos obrigatórios aceitos em branco

---

## Objetivo

Verificar que o sistema bloqueia o cadastro quando os campos obrigatórios estão vazios.

---

## Pré-condições

- Usuário está autenticado no sistema
- Usuário está na tela de cadastro de idoso

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Nome | "" (vazio) | Inválida |
| CPF | "" (vazio) | Inválida |
| Data de nascimento | "" (vazio) | Inválida |

---

## Passos de Execução

1. Acessar a tela de cadastro de idoso
2. Deixar todos os campos obrigatórios em branco
3. Clicar em "Salvar"

---

## Resultado Esperado

Sistema bloqueia o envio e exibe mensagem de erro indicando os campos obrigatórios não preenchidos.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente