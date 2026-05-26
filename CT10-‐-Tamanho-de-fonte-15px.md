# CT10 — Tamanho de fonte: 15px

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Controle de Falha
**Integrante:** Isabelle
**Modo de falha relacionado:** F10 — Fonte abaixo do tamanho mínimo de acessibilidade

---

## Objetivo

Verificar que textos com 15px são identificados como fora do padrão de acessibilidade (borda inválida — um abaixo do mínimo).

---

## Pré-condições

- Acesso ao CSS da aplicação para alteração temporária

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| font-size | 15px | Borda inválida |

---

## Passos de Execução

1. Alterar temporariamente o CSS de um elemento de texto para font-size: 15px
2. Inspecionar o elemento no navegador
3. Verificar se o tamanho está abaixo do mínimo estabelecido (16px)

---

## Resultado Esperado

Elemento identificado como fora do padrão — font-size abaixo de 16px viola o critério de acessibilidade do sistema.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente