# CT11 — Lembrete: exatamente 24h antes da consulta

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Controle de Falha
**Integrante:** Isabelle
**Modo de falha relacionado:** F2 — Lembrete não disparado 24h antes

---

## Objetivo

Verificar que o lembrete é disparado quando faltam exatamente 24h para a consulta (borda exata da janela de envio).

---

## Pré-condições

- Consulta agendada para exatamente 24h no futuro
- Serviço de lembretes ativo

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| Tempo até a consulta | 24h exatas | Borda válida |

---

## Passos de Execução

1. Cadastrar uma consulta para daqui a exatamente 24h
2. Aguardar ou simular o disparo do serviço de lembretes
3. Verificar o log de envio de lembretes

---

## Resultado Esperado

Lembrete registrado no log e enviado ao usuário dentro da janela de 24h.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente