# CT15 — Cadastro de médico: combinações de CRM e nome

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Controle de Falha
**Integrante:** Guilherme
**Modo de falha relacionado:** F5 — CRM duplicado aceito no cadastro de médico

---

## Objetivo

Verificar o comportamento do sistema para combinações de CRM novo/duplicado e nome válido/vazio.

---

## Pré-condições

- Médico com CRM "12345-SP" já cadastrado no sistema
- Usuário está na tela de cadastro de médico

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 | C4 |
|----------|----|----|----|----|
| CRM já existe? | Não | Sim | Não | Sim |
| Nome preenchido? | Sim | Sim | Não | Não |
| **Resultado esperado** | Médico cadastrado | Erro: CRM duplicado | Erro: nome obrigatório | Erro: CRM e nome |

---

## Passos de Execução

1. C1: preencher CRM novo e nome válido → salvar
2. C2: preencher CRM já existente e nome válido → salvar
3. C3: preencher CRM novo e deixar nome em branco → salvar
4. C4: preencher CRM já existente e deixar nome em branco → salvar

---

## Resultado Esperado

Apenas C1 conclui o cadastro. C2 bloqueia por CRM duplicado. C3 bloqueia por nome vazio. C4 bloqueia por ambos.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente