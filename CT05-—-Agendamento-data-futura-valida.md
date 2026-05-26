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

## Resultado Esperado

Consulta salva com sucesso e mensagem de confirmação exibida ao usuário.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente