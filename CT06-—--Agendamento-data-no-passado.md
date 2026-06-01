# CT06 — Agendamento: data no passado

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Controle de Falha
**Integrante:** Leticia
**Modo de falha relacionado:** F8 — Agendamento com data no passado permitido

---

## Objetivo

Verificar que o sistema rejeita o agendamento quando a data selecionada é anterior ao dia atual.

---

## Pré-condições

- Idoso e médico cadastrados no sistema
- Usuário está na tela de agendamento

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Data | Ontem | Inválida |
| Médico | "Dr. João" | Válida |
| Especialidade | "Cardiologia" | Válida |

---

## Passos de Execução

1. Acessar a tela de agendamento
2. Selecionar uma data anterior ao dia atual
3. Clicar em "Agendar"

---

## Resultado Obtido

Sistema bloqueou o agendamento e exibiu mensagem "Data inválida", conforme execução automatizada (Robot — UI2 Agendamento CT02, 29/05/2026).

## Status

> ✅ **Aprovado** — validado via teste de interface automatizado