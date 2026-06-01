# Modelagem — Teste de Interface: Cadastro de Usuário

**Tela testada:** Tela de Cadastro (http://localhost:3000/)

**Técnica utilizada:** Particionamento de Equivalência

## Interface

A tela de cadastro possui os campos Nome, E-mail e Senha. O sistema valida os dados informados antes de realizar o cadastro do usuário.

## Partições de Equivalência

### Campo: Nome

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Nome inválido | Nome com menos de 3 caracteres | Mensagem "Nome deve ter pelo menos 3 caracteres" |
| P2 | Nome válido | Nome com 3 caracteres ou mais | Continua a validação |

### Campo: E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | E-mail inválido | E-mail em formato incorreto | Mensagem "E-mail inválido" |
| P2 | E-mail válido | E-mail em formato correto | Continua a validação |

### Campo: Senha

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Senha inválida | Senha com menos de 6 caracteres | Mensagem "Senha deve ter pelo menos 6 caracteres" |
| P2 | Senha válida | Senha com 6 caracteres ou mais | Cadastro realizado |

## Casos de Teste Derivados

| Caso | Nome | E-mail | Senha | Resultado Esperado |
|---------|---------|---------|---------|---------|
| CT01 | Guilherme Teste Robot | guilherme.robot999@email.com | 123456 | Cadastro realizado! Faça login para continuar. |
| CT02 | Gu | guilherme.nomeinvalido@email.com | 123456 | Nome deve ter pelo menos 3 caracteres |
| CT03 | Guilherme Teste | emailinvalido | 123456 | E-mail inválido |
| CT04 | Guilherme Teste | guilherme.senhainvalida@email.com | 123 | Senha deve ter pelo menos 6 caracteres |