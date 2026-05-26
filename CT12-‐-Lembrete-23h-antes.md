# CT12 — Lembrete: 23h antes da consulta

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Controle de Falha
**Integrante:** Isabelle
**Modo de falha relacionado:** F2 — Lembrete não disparado 24h antes

---

## Objetivo

Verificar que o lembrete de 24h não é disparado quando já passou a janela de envio (faltam apenas 23h — um abaixo da borda).

---

## Pré-condições

- Consulta agendada para daqui a 23h
- Serviço de lembretes ativo

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Tempo até a consulta | 23h | Borda inválida para lembrete de 24h |

---

## Passos de Execução

1. Cadastrar uma consulta para daqui a 23h
2. Verificar o log de lembretes

---

## Resultado Esperado

Lembrete de 24h não é disparado pois a janela já passou. O lembrete de 1h será disparado no momento correto.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente