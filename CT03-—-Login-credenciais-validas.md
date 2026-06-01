# CT03 — Login: credenciais válidas

**Técnica:** Partição de Equivalência
**Tipo:** Teste de Aceite
**Integrante:** Leticia
**Requisito relacionado:** R1 — Acesso autenticado ao sistema

---

## Objetivo

Verificar que o usuário consegue autenticar com e-mail e senha corretos.

---

## Pré-condições

- Usuário cadastrado no sistema com e-mail "teste@email.com" e senha "Senha@123"
- Usuário está na tela de login

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| E-mail | "teste@email.com" | Válida |
| Senha | "Senha@123" | Válida |

---

## Passos de Execução

1. Acessar a tela de login
2. Preencher e-mail e senha corretos
3. Clicar em "Entrar"

---

## Resultado Obtido

Usuário autenticado e redirecionado para a tela inicial. Validado em três frentes: API (Postman — API1 Login, 200 OK), interface (Robot — UI1 Login) e teste de API da Leticia (CT11), todos em 29/05/2026.

## Status

> ✅ **Aprovado** — validado via API e interface