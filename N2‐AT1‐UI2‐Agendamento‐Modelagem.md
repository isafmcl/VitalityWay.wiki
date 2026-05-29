# Modelagem — Teste de Interface 2: Agendamento de Consulta

**Tela testada:** Tela de Agendamento (`http://localhost:3000` → menu Consultas)

**Técnica: Particionamento de Equivalência com Análise de Valor Limite (BVA)**

## Interface

A tela de agendamento possui campos: Idoso (select), Médico (select), Data (input date), Hora (input time) e Local (input text). O campo Data é o foco desta modelagem.

### Partições de Equivalência — campo `data`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Data vazia | Campo não preenchido | "Data obrigatória" |
| P2 | Data passada | Data anterior ao dia atual | "Data inválida" |
| P3 | Data futura válida | Data posterior ao dia atual | "Consulta agendada com sucesso" |

### Casos de Teste Derivados

| Caso | Data | Resultado Esperado |
|------|------|--------------------|
| CT01 | (vazio) | "Data obrigatória" |
| CT02 | 2020-01-01 (passada) | "Data inválida" |
| CT03 | 2026-07-10 (futura) | "Consulta agendada com sucesso" |

> Para todos os casos, os demais campos (idoso, médico, hora, local) são preenchidos corretamente para isolar o campo data como único fator de teste.