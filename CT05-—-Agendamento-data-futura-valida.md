# CT05 — Agendamento: data futura válida

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Aceite
**Integrante:** Leticia
**Requisito relacionado:** R2 — RF02 Agendamento de consulta

---

## Objetivo

Verificar que o sistema aceita o agendamento quando todos os campos estão preenchidos com dados válidos e a data é futura.

---

## Pré-condições

- Idoso cadastrado no sistema
- Médico cadastrado no sistema
- Usuário está na tela de agendamento

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Data | Amanhã | Válida |
| Médico | "Dr. João" | Válida |
| Especialidade | "Cardiologia" | Válida |

---

## Passos de Execução

1. Acessar a tela de agendamento
2. Preencher todos os campos com os dados acima
3. Clicar em "Agendar"

---

## Resultado Obtido

Consulta agendada com sucesso e mensagem de confirmação exibida, conforme execução automatizada (Robot — UI2 Agendamento CT03) e teste de API da Leticia (CT12), em 29/05/2026.

## Status

> ✅ **Aprovado** — validado via API e interface