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

## Resultado Esperado

Sistema exibe mensagem de erro e não realiza o login.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente