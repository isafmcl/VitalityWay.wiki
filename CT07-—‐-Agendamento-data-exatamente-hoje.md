# CT07 — Agendamento: data exatamente hoje

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Controle de Falha
**Integrante:** Isabelle
**Modo de falha relacionado:** F8 — Agendamento com data no passado permitido

---

## Objetivo

Verificar o comportamento do sistema quando a data selecionada é exatamente o dia atual (borda inferior inválida).

---

## Pré-condições

- Idoso e médico cadastrados no sistema
- Usuário está na tela de agendamento

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Data | Hoje (data atual) | Borda inferior inválida |
| Médico | "Dr. João" | Válida |
| Especialidade | "Cardiologia" | Válida |

---

## Passos de Execução

1. Acessar a tela de agendamento
2. Selecionar a data de hoje
3. Clicar em "Agendar"

---

## Resultado Esperado

Sistema bloqueia o agendamento — consulta no mesmo dia não é permitida pela regra de negócio.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente