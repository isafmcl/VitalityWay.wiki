# CT08 — Agendamento: data exatamente amanhã

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Aceite
**Integrante:** Isabelle
**Requisito relacionado:** R2 — RF02 Agendamento de consulta

---

## Objetivo

Verificar que o sistema aceita o agendamento para o dia imediatamente seguinte ao atual (borda inferior válida).

---

## Pré-condições

- Idoso e médico cadastrados no sistema
- Usuário está na tela de agendamento

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Data | Amanhã (hoje + 1 dia) | Borda inferior válida |
| Médico | "Dr. João" | Válida |
| Especialidade | "Cardiologia" | Válida |

---

## Passos de Execução

1. Acessar a tela de agendamento
2. Selecionar a data de amanhã
3. Clicar em "Agendar"

---

## Resultado Esperado

Consulta salva com sucesso e confirmação exibida.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente