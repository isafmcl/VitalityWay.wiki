# CT14 — Agendamento: combinações de campos obrigatórios

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Controle de Falha
**Integrante:** Guilherme
**Modo de falha relacionado:** F7 — Campos obrigatórios aceitos em branco

---

## Objetivo

Verificar o comportamento do sistema para diferentes combinações de preenchimento dos campos obrigatórios do agendamento.

---

## Pré-condições

- Idoso e médico cadastrados no sistema
- Usuário está na tela de agendamento

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 | C4 |
|----------|----|----|----|----|
| Data preenchida? | Sim | Não | Sim | Não |
| Médico selecionado? | Sim | Sim | Não | Não |
| **Resultado esperado** | Consulta agendada | Erro: data obrigatória | Erro: médico obrigatório | Erro: ambos obrigatórios |

---

## Passos de Execução

1. C1: preencher data e médico → clicar em "Agendar"
2. C2: deixar data em branco, selecionar médico → clicar em "Agendar"
3. C3: preencher data, não selecionar médico → clicar em "Agendar"
4. C4: deixar data e médico em branco → clicar em "Agendar"

---

## Resultado Esperado

Apenas C1 conclui o agendamento. C2, C3 e C4 bloqueiam o envio com mensagem específica por campo.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente