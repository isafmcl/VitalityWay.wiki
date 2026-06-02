# Modelo de Caso de Teste

Esta página define o **template padrão** para documentação de casos de teste do VitalityWay. Todos os casos de teste — tanto modelados (CT#) quanto de controle de falha (TF#) — devem seguir este modelo.

---

## Template

> Copie a estrutura abaixo ao criar uma nova página de caso de teste.

---

**# CT[XX] — [Nome do Caso de Teste]**

**Técnica:** [Partição de Equivalência | Análise de Valor de Borda | Tabela de Decisão]

**Tipo:** [Teste de Aceite | Teste de Controle de Falha]

**Integrante:** [Nome do responsável pela modelagem]

**Requisito relacionado:** [R# — descrição] *(quando aplicável)*

**Modo de falha relacionado:** [F# — descrição] *(quando aplicável)*

---

## Objetivo

Breve descrição do que este teste verifica.

---

## Pré-condições

- [Condição que deve ser verdadeira antes de executar o teste]

---

## Dados de Entrada

| Campo   | Valor   | Classe / Partição                                     |
| ------- | ------- | ----------------------------------------------------- |
| [campo] | [valor] | [válida / inválida / borda inferior / borda superior] |

---

## Passos de Execução

1. [Passo 1]
2. [Passo 2]

---

## Resultado Esperado

[Comportamento correto do sistema]

---

## Resultado Obtido

A preencher após execução.

---

## Status

> ⬜ **Pendente** — caso modelado, aguardando execução

*(Após execução, substituir por uma das opções abaixo)*

> ✅ **Aprovado** — validado via [ferramenta/tipo de teste]

> ❌ **Reprovado** — [descrição do comportamento incorreto]

> 🟡 **Parcial** — cenário principal aprovado; demais combinações pendentes

---

## Instruções de Preenchimento

**Técnica de caixa-preta utilizada:**

- **Partição de Equivalência** — dividir os valores de entrada em classes válidas e inválidas; um representante de cada classe é suficiente.
- **Análise de Valor de Borda** — testar os valores nos limites de cada partição (mínimo, máximo, imediatamente abaixo e acima).
- **Tabela de Decisão** — mapear combinações de condições de entrada e os resultados esperados para cada combinação.

**Convenção de IDs:**

- Casos de teste modelados: `CT01`, `CT02`, `CT03`...
- Testes de controle de falha: `TF1`, `TF2`, `TF3`...

**Divisão por técnica e integrante:**

| Bloco     | Técnica                  | Integrante |
| --------- | ------------------------ | ---------- |
| CT01–CT06 | Partição de Equivalência | Leticia    |
| CT07–CT12 | Análise de Valor de Borda| Isabelle   |
| CT13–CT18 | Tabela de Decisão        | Guilherme  |
