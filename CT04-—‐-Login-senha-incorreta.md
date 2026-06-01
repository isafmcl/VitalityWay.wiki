# CT04 — Login: senha incorreta

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Controle de Falha
**Integrante:** Leticia
**Modo de falha relacionado:** F3 — Falha de autenticação com credenciais corretas

---

## Objetivo

Verificar que o sistema rejeita o login com senha errada e exibe mensagem adequada.

---

## Pré-condições

- Usuário cadastrado no sistema com e-mail "teste@email.com"
- Usuário está na tela de login

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| E-mail | "teste@email.com" | Válida |
| Senha | "senhaerrada" | Inválida |

---

## Passos de Execução

1. Acessar a tela de login
2. Preencher o e-mail correto e uma senha incorreta
3. Clicar em "Entrar"

---

## Resultado Obtido

Sistema exibiu mensagem "Credenciais inválidas" e não realizou o login, conforme execução na API (Postman — API1, 401) e na interface (Robot — UI1 CT04), em 29/05/2026.

## Status

> ✅ **Aprovado** — validado via API e interface