# CT13 — Login: combinações de e-mail e senha

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Aceite e Controle de Falha
**Integrante:** Guilherme
**Requisito relacionado:** R1
**Modo de falha relacionado:** F3 — Falha de autenticação com credenciais corretas

---

## Objetivo

Verificar o comportamento do sistema para todas as combinações possíveis de e-mail e senha válidos/inválidos.

---

## Pré-condições

- Usuário cadastrado com e-mail "teste@email.com" e senha "Senha@123"
- Usuário está na tela de login

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 | C4 |
|----------|----|----|----|----|
| E-mail cadastrado? | Sim | Sim | Não | Não |
| Senha correta? | Sim | Não | Sim | Não |
| **Resultado esperado** | Login realizado | Erro de autenticação | Erro de autenticação | Erro de autenticação |

---

## Passos de Execução

1. C1: preencher e-mail e senha corretos → clicar em "Entrar"
2. C2: preencher e-mail correto e senha errada → clicar em "Entrar"
3. C3: preencher e-mail não cadastrado e qualquer senha → clicar em "Entrar"
4. C4: preencher e-mail não cadastrado e senha errada → clicar em "Entrar"

---

## Resultado Esperado

Apenas C1 realiza o login com sucesso. C2, C3 e C4 exibem mensagem de erro sem revelar qual campo está incorreto.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente