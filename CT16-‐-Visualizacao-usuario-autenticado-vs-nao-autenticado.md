# CT16 — Visualização de consultas: autenticado vs. não autenticado

**Técnica:** Tabela de Decisão
**Tipo:** Teste de Controle de Falha
**Integrante:** Guilherme
**Modo de falha relacionado:** F4 — Dados de outro usuário exibidos na sessão

---

## Objetivo

Verificar que o acesso às consultas depende corretamente do estado de autenticação e da titularidade dos dados.

---

## Pré-condições

- Usuário A e Usuário B cadastrados com consultas distintas
- URL de uma consulta do Usuário B conhecida

---

## Tabela de Decisão

| Condição | C1 | C2 | C3 |
|----------|----|----|----|
| Usuário autenticado? | Sim | Sim | Não |
| Consulta pertence ao usuário logado? | Sim | Não | — |
| **Resultado esperado** | Exibe consulta | Erro 403 | Redireciona para login |

---

## Passos de Execução

1. C1: autenticar como Usuário A e acessar suas próprias consultas
2. C2: autenticar como Usuário A e tentar acessar diretamente a URL de uma consulta do Usuário B
3. C3: sem autenticação, tentar acessar qualquer rota protegida

---

## Resultado Esperado

C1 exibe as consultas corretamente. C2 retorna erro 403 sem expor dados do Usuário B. C3 redireciona para a tela de login.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente