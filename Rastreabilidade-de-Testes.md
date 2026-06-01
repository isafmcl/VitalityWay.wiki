# Rastreabilidade de Testes — VitalityWay

Esta página consolida toda a cobertura de testes do projeto, separando os testes **modelados** (documentação das técnicas) dos testes **executados** (com evidências).

---

## 1. Testes Executados — N2 AT1

Testes efetivamente rodados, com evidências registradas nas páginas de relatório.

| ID | Alvo | Tipo | Ferramenta | Técnica | Casos | Resultado | Responsável |
|----|------|------|-----------|---------|:-----:|:---------:|-------------|
| API1 | `POST /login` | API | Postman | Part. Equivalência | 5 | ✅ 5/5 | Isabelle |
| API2 | `POST /medicos` | API | Postman | Tabela de Decisão | 4 | ✅ 4/4 | Isabelle |
| UI1 | Tela de Login | Interface | Robot + Selenium | Part. Equivalência | 4 | ✅ 4/4 | Isabelle |
| UI2 | Agendamento | Interface | Robot + Selenium | Part. Equivalência | 3 | ✅ 3/3 | Isabelle |
| UI3 | Cadastro de Usuário | Interface | Robot + Selenium | Part. Equivalência | 4 | ✅ 4/4 | Guilherme |
| UI4 | Cadastro de Médico | Interface | Robot + Selenium | Part. Equivalência | 1 | ✅ 1/1 | Guilherme |

**Total executado:** 21 casos · 21 aprovados · 0 reprovados

---

## 2. Testes Modelados — Casos de Teste (CT01–CT18)

Casos modelados aplicando as três técnicas de teste de caixa-preta. Documentam a derivação dos cenários; execução não obrigatória nesta etapa.

| CT | Caso | Requisito | Técnica | Status |
|----|------|-----------|---------|:------:|
| CT01 | Cadastro de idoso — dados válidos | RF01 | Part. Equivalência | ⬜ Modelado |
| CT02 | Cadastro de idoso — campos em branco | RF01 | Part. Equivalência | ⬜ Modelado |
| CT03 | Login — credenciais válidas | Login | Part. Equivalência | ⬜ Modelado |
| CT04 | Login — senha incorreta | Login | Part. Equivalência | ⬜ Modelado |
| CT05 | Agendamento — data futura válida | RF02 | Part. Equivalência | ⬜ Modelado |
| CT06 | Agendamento — data no passado | RF02 | Part. Equivalência | ⬜ Modelado |
| CT07 | Agendamento — data exatamente hoje | RF02 | Valor Limite (BVA) | ⬜ Modelado |
| CT08 | Agendamento — data exatamente amanhã | RF02 | Valor Limite (BVA) | ⬜ Modelado |
| CT09 | Tamanho de fonte 16px | RNF01 | Valor Limite (BVA) | ⬜ Modelado |
| CT10 | Tamanho de fonte 15px | RNF01 | Valor Limite (BVA) | ⬜ Modelado |
| CT11 | Lembrete 24h antes | RF03 | Valor Limite (BVA) | ⬜ Modelado |
| CT12 | Lembrete 23h antes | RF03 | Valor Limite (BVA) | ⬜ Modelado |
| CT13 | Login — combinações email e senha | Login | Tabela de Decisão | ⬜ Modelado |
| CT14 | Agendamento — combinações campos obrigatórios | RF02 | Tabela de Decisão | ⬜ Modelado |
| CT15 | Cadastro médico — combinações CRM e nome | Médico | Tabela de Decisão | ⬜ Modelado |
| CT16 | Visualização — autenticado vs não autenticado | RF04 | Tabela de Decisão | ⬜ Modelado |
| CT17 | Lembrete — consulta ativa vs cancelada | RF03 | Tabela de Decisão | ⬜ Modelado |
| CT18 | Histórico — passadas vs futuras vs canceladas | RF05 | Tabela de Decisão | ⬜ Modelado |

---

## 3. Cobertura por Técnica 

| Técnica | Onde está aplicada |
|---------|--------------------|
| **Partição de Equivalência (PE)** | CT01–CT06 · API1 · UI1 · UI2 · UI3 |
| **Valor Limite (BVA)** | CT07–CT12 |
| **Tabela de Decisão (TD)** | CT13–CT18 · API2 |

As três técnicas estão cobertas tanto na modelagem quanto na execução.