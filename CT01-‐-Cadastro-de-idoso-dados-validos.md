# CT01 — Cadastro de idoso: dados válidos

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Aceite
**Integrante:** Leticia
**Requisito relacionado:** R1 — RF01 Cadastro de idoso

---

## Objetivo

Verificar que o sistema aceita o cadastro quando todos os campos obrigatórios são preenchidos com dados válidos.

---

## Pré-condições

- Usuário está autenticado no sistema
- Usuário está na tela de cadastro de idoso

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Nome | "Maria Silva" | Válida |
| CPF | "123.456.789-00" | Válida |
| Data de nascimento | "10/05/1945" | Válida |

---

## Passos de Execução

1. Acessar a tela de cadastro de idoso
2. Preencher todos os campos com os dados acima
3. Clicar em "Salvar"

---

## Resultado Esperado

Idoso cadastrado com sucesso e mensagem de confirmação exibida na tela.

## Resultado Obtido

Cadastro realizado com sucesso e mensagem de confirmação exibida na tela, conforme validado na execução automatizada (Robot Framework — UI3 Cadastro de Usuário, 30/05/2026).

## Status

> ✅ **Aprovado** — validado via teste de interface automatizado