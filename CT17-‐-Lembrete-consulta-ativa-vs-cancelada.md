# CT17 — Lembrete: consulta ativa vs. cancelada

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Controle de Falha
**Integrante:** Guilherme
**Modo de falha relacionado:** F2 — Lembrete não disparado 24h antes

---

## Objetivo

Verificar que lembretes são enviados apenas para consultas ativas, não para canceladas ou fora da janela de 24h.

---

## Pré-condições

- Serviço de lembretes ativo
- Possibilidade de criar e cancelar consultas no sistema

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 |
|----------|----|----|----|
| Consulta dentro da janela de 24h? | Sim | Sim | Não |
| Status da consulta | Ativa | Cancelada | Ativa |
| **Resultado esperado** | Lembrete enviado | Sem lembrete | Sem lembrete |

---

## Passos de Execução

1. C1: criar consulta ativa para 24h no futuro → verificar log de lembretes
2. C2: criar consulta, cancelá-la → verificar que nenhum lembrete foi disparado
3. C3: criar consulta para 48h no futuro → verificar que lembrete de 24h ainda não foi disparado

---

## Resultado Esperado

Apenas C1 gera lembrete. C2 e C3 não disparam lembrete.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente