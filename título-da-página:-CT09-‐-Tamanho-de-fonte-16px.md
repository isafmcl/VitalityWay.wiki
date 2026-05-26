# CT09 — Tamanho de fonte: exatamente 16px

**Técnica:** Análise de Valor de Borda
**Tipo:** Teste de Controle de Falha
**Integrante:** Isabelle
**Modo de falha relacionado:** F10 — Fonte abaixo do tamanho mínimo de acessibilidade

---

## Objetivo

Verificar que textos com exatamente 16px são aceitos como dentro do padrão de acessibilidade (borda mínima válida).

---

## Pré-condições

- Acesso à aplicação com ferramenta de inspeção de elementos (ex: DevTools do navegador)

---

## Dados de Entrada

| Campo | Valor | Classe |
|-------|-------|--------|
| font-size | 16px | Borda mínima válida |

---

## Passos de Execução

1. Abrir a tela principal do sistema no navegador
2. Abrir o DevTools (F12) e inspecionar os elementos de texto
3. Verificar o valor de font-size para cada elemento informativo

---

## Resultado Esperado

Todos os textos informativos apresentam font-size de no mínimo 16px.

## Resultado Obtido

A preencher após execução.

## Status

- [x] Pendente