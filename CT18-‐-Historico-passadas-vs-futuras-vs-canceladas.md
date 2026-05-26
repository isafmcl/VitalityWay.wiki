# CT18 — Histórico: passadas vs. futuras vs. canceladas

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Aceite
**Integrante:** Guilherme
**Requisito relacionado:** R5 — RF05 Histórico de consultas

---

## Objetivo

Verificar que o histórico exibe apenas consultas passadas concluídas, excluindo futuras e canceladas.

---

## Pré-condições

- Sistema com consultas nos três estados abaixo cadastradas
- Usuário autenticado e na tela de histórico

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 |
|----------|----|----|----|
| Data da consulta | Passada | Futura | Passada |
| Status | Concluída | Agendada | Cancelada |
| **Aparece no histórico?** | Sim | Não | Não |

---

## Passos de Execução

1. Cadastrar uma consulta passada com status "Concluída" (C1)
2. Cadastrar uma consulta futura com status "Agendada" (C2)
3. Cadastrar uma consulta passada com status "Cancelada" (C3)
4. Acessar a tela de histórico
5. Verificar quais consultas aparecem na listagem

---

## Resultado Esperado

Apenas C1 aparece no histórico. C2 e C3 não são exibidas.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente