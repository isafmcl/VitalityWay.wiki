# Modelo de Caso de Teste

Esta página define o **template padrão** para documentação de casos de teste do VitalityWay. Todos os casos de teste — tanto de aceite (T#) quanto de controle de falha (TF#) — devem seguir este modelo.

---

## Template

> Copie a estrutura abaixo ao criar uma nova página de caso de teste.

---

**# [ID] — [Nome do Caso de Teste]**

**Técnica:** [Partição de Equivalência | Análise de Valor de Borda | Tabela de Decisão]

**Tipo:** [Teste de Aceite | Teste de Controle de Falha]

**Requisito relacionado:** [R# — descrição] *(quando aplicável)*

**Modo de falha relacionado:** [F# — descrição] *(quando aplicável)*

---

**Objetivo**

Breve descrição do que este teste verifica.

---

**Pré-condições**

- [Condição que deve ser verdadeira antes de executar o teste]

---

**Dados de Entrada**

| Campo | Valor | Classe / Partição |
|---|---|---|
| [campo] | [valor] | [válida / inválida / borda inferior / borda superior] |

---

**Passos de Execução**

1. [Passo 1]
2. [Passo 2]

---

**Resultado Esperado**

- [Comportamento correto do sistema]

**Resultado Obtido**

- A preencher após execução

**Status**

- [ ] Pendente
- [ ] Em construção
- [ ] Implementado
- [ ] Aprovado
- [ ] Reprovado

---

## Instruções de Preenchimento

**Técnica de caixa preta utilizada:**
- **Partição de Equivalência** — dividir os valores de entrada em classes válidas e inválidas; um representante de cada classe é suficiente.
- **Análise de Valor de Borda** — testar os valores nos limites de cada partição (mínimo, máximo, imediatamente abaixo e acima).
- **Tabela de Decisão** — mapear combinações de condições de entrada e os resultados esperados para cada combinação.

**Convenção de IDs:**
- Testes de aceite: `T1`, `T2`, `T3`...
- Testes de controle de falha: `TF1`, `TF2`, `TF3`...


