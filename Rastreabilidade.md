# Rastreabilidade de Requisitos

Esta página apresenta a matriz de rastreabilidade do VitalityWay, relacionando
as Histórias de Usuário (HUs) com os Requisitos Funcionais (RFs),
as Regras de Negócio (RNs) e os critérios de qualidade do Plano de Qualidade.

---

## Matriz de Rastreabilidade: HU × RF × RN

| História de Usuário | Requisito Funcional | Regra de Negócio |
|---|---|---|
| HU01 — Visualizar próximas consultas | RF01 — Listar consultas agendadas | RN01 — Exibir apenas consultas futuras do usuário logado |
| HU02 — Cadastrar nova consulta | RF02 — Formulário de agendamento | RN02 — Data não pode ser no passado; médico deve estar cadastrado |
| HU03 — Receber lembrete | RF03 — Envio de notificação | RN03 — Lembrete enviado 24h e 1h antes da consulta |
| HU04 — Visualizar histórico | RF04 — Listar consultas passadas | RN04 — Histórico visível apenas para o cuidador vinculado ao idoso |
| HU05 — Cadastrar médicos | RF05 — CRUD de médicos e especialidades | RN05 — CRM deve ser único no sistema |

---

## Matriz de Rastreabilidade: RF × Atributo de Qualidade

| Requisito Funcional | Usabilidade | Confiabilidade | Desempenho | Segurança |
|---|---|---|---|---|
| RF01 — Listar consultas | ✅ (interface clara) | ✅ (dados consistentes) | ✅ (≤ 2s) | ✅ (acesso restrito) |
| RF02 — Agendamento | ✅ (≤ 3 passos) | ✅ (sem perda de dados) | ✅ (≤ 3s) | ✅ (login obrigatório) |
| RF03 — Notificações | — | ✅ (reenvio em falha) | — | — |
| RF04 — Histórico | ✅ (fácil navegação) | ✅ (completo e correto) | ✅ (≤ 2s) | ✅ (acesso restrito) |
| RF05 — Cadastro médico | ✅ (formulário simples) | ✅ (sem duplicatas) | — | ✅ (apenas admin) |

---

## Observações

- Requisitos sem cobertura de qualidade devem ser revisados.
- A rastreabilidade deve ser atualizada a cada nova HU ou RF adicionado.
- Os itens desta matriz se baseiam nas páginas:
  [Histórias de Usuário](./Histórias-de-Usuário) |
  [Requisitos Funcionais](./Requisitos-Funcionais-e-Critérios-de-Aceitação) |
  [Regras de Negócio](./Regras-de-Negócio) |
  [Plano de Qualidade](./Plano-de-Qualidade)