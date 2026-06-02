# Rastreabilidade de Requisitos

Esta página apresenta a matriz de rastreabilidade do VitalityWay, relacionando os **testes de aceite** (T#) e os **testes de controle de falha** (TF#) com os **requisitos** (R#) e os **modos de falha** (F#) identificados na análise FMEA.

---

## Índices

### Requisitos (R#)

| #  | Requisito                                                      |
| --- | -------------------------------------------------------------- |
| R1 | RF01 — Cadastro de idoso com dados pessoais                    |
| R2 | RF02 — Agendamento de consulta vinculada a idoso e médico      |
| R3 | RF03 — Envio de lembrete automático 24h antes da consulta      |
| R4 | RF04 — Visualização de consultas futuras                       |
| R5 | RF05 — Visualização do histórico de consultas passadas         |
| R6 | RNF01 — Interface acessível (fonte ≥ 16px, contraste adequado) |

### Modos de Falha (F#)

| #   | Modo de Falha                                                  |
| --- | -------------------------------------------------------------- |
| F1  | Consulta não é salva após preenchimento do formulário          |
| F2  | Lembrete não é disparado 24h antes da consulta                 |
| F3  | Usuário não consegue autenticar mesmo com credenciais corretas |
| F4  | Consultas de outro usuário são exibidas na tela                |
| F5  | Médico cadastrado com CRM duplicado                            |
| F6  | Histórico de consultas exibido de forma incompleta             |
| F7  | Campos obrigatórios do cadastro de idoso aceitos em branco     |
| F8  | Sistema permite agendar consulta com data no passado           |
| F9  | Consultas canceladas aparecem na lista de consultas futuras    |
| F10 | Textos exibidos abaixo do tamanho mínimo de 16px               |

### Testes de Aceite (T#)

| #   | Descrição                                                                   |
| --- | --------------------------------------------------------------------------- |
| T1  | Cadastro de idoso com todos os campos obrigatórios preenchidos corretamente |
| T2  | Tentativa de cadastro de idoso com campos obrigatórios em branco            |
| T3  | Agendamento de consulta com data futura, médico e especialidade válidos     |
| T4  | Tentativa de agendamento com data no passado                                |
| T5  | Envio de lembrete 24h antes da consulta agendada                            |
| T6  | Verificação de que consultas futuras são exibidas corretamente na listagem  |
| T7  | Verificação de que consultas passadas aparecem no histórico                 |
| T8  | Verificação de que consultas canceladas não aparecem entre as futuras       |
| T9  | Login com credenciais válidas e inválidas                                   |
| T10 | Verificação de acessibilidade: tamanho de fonte mínimo de 16px              |

### Testes de Controle de Falha (TF#)

| #    | Descrição                                                                    |
| ---- | ---------------------------------------------------------------------------- |
| TF1  | Teste de confirmação de salvamento de consulta (sucesso e falha simulada)    |
| TF2  | Teste de disparo e log de lembrete 24h antes da consulta                     |
| TF3  | Teste de autenticação com token expirado e recuperação de senha              |
| TF4  | Teste de isolamento de dados por sessão entre usuários distintos             |
| TF5  | Teste de validação de CRM duplicado no cadastro de médico                    |
| TF6  | Teste de completude do histórico com volume controlado de registros          |
| TF7  | Teste de validação de campos obrigatórios no cadastro de idoso (front e API) |
| TF8  | Teste de bloqueio de data passada no agendamento (interface e API)           |
| TF9  | Teste de exibição apenas de consultas ativas na lista de futuras             |
| TF10 | Teste de tamanho mínimo de fonte em diferentes telas e viewports             |

---

## Legenda de Estados

| Estado | Significado   |
| ------ | ------------- |
| P      | Pendente      |
| C      | Em construção |
| I      | Implementado  |
| A      | Aprovado      |
| R      | Reprovado     |
| -      | Não se aplica |

---

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1    | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   |
| T2    | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   |
| T3    | -  | A  | -  | -  | -  | -  | A  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| T4    | -  | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -   |
| T5    | -  | -  | P  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   |
| T6    | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| T7    | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -   |
| T8    | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| T9    | -  | -  | -  | -  | -  | -  | -  | -  | A  | A  | -  | -  | -  | -  | -  | -   |
| T10   | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |
| TF1   | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF2   | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -  | -   |
| TF3   | -  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -  | -   |
| TF4   | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  | -   |
| TF5   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -  | -   |
| TF6   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  | -  | -   |
| TF7   | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -  | -   |
| TF8   | -  | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -   |
| TF9   | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -   |
| TF10  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P   |

> Os testes marcados como **A (Aprovado)** correspondem aos casos efetivamente executados na atividade N2 AT1. Os demais permanecem **P (Pendente)** por serem testes modelados ainda não executados.

---

## Modelagem dos Casos de Teste (CT01–CT18)

| Bloco     | Técnica                   | Integrante | Casos                                                |
| --------- | ------------------------- | ---------- | ---------------------------------------------------- |
| CT01–CT06 | Partição de Equivalência  | Leticia    | Cadastro de idoso, Login, Agendamento                |
| CT07–CT12 | Análise de Valor de Borda | Isabelle   | Datas-limite de agendamento, fonte, lembrete         |
| CT13–CT18 | Tabela de Decisão         | Guilherme  | Combinações de login, agendamento, médico, histórico |

---

## Execução dos Testes (N2 AT1)

| Teste | Alvo | Tipo | Técnica | Ferramenta | Resultado | Integrante | Página |
| ----- | ---- | ---- | ------- | ---------- | :-------: | ---------- | ------ |
| API1 | `POST /login` | API | Part. Equivalência | Postman | ✅ 5/5 | Isabelle | [API1‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API1%E2%80%90Relatorio) |
| API2 | `POST /consulta` | API | Tabela de Decisão | Postman | ✅ 4/4 | Isabelle | [API2‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API2%E2%80%90Relatorio%E2%80%90Medico) |
| UI1 | Tela de Login | Interface | Part. Equivalência | Robot + Selenium | ✅ 4/4 | Isabelle | [UI1‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Relatorio) |
| UI2 | Agendamento | Interface | Part. Equivalência | Robot + Selenium | ✅ 3/3 | Isabelle | [UI2‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Relatorio) |
| UI3 | Cadastro de Usuário | Interface | Part. Equivalência | Robot + Selenium | ✅ 4/4 | Guilherme | [UI3‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Relatorio) |
| UI4 | Cadastro de Médico | Interface | Part. Equivalência | Robot + Selenium | ✅ 1/1 | Guilherme | [UI4‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Relatorio) |
| API5 | Login com credenciais inválidas | API | Part. Equivalência | Postman | ✅ | Leticia | [API5‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/API5-%E2%80%94-Login-com-Credenciais-Inv%C3%A1lidas-%E2%80%94-Relat%C3%B3rio) |
| API6 | Cadastro de médico sem token | API | Part. Equivalência | Postman | ✅ | Leticia | [API6‑Relatorio](https://github.com/isafmcl/VitalityWay/wiki/API6-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Token-%E2%80%94-Relat%C3%B3rio) |

**Cobertura por integrante:** os três membros participaram da **modelagem** (Leticia → PE, Isabelle → BVA, Guilherme → TD) e da **execução** (Isabelle → API1/API2/UI1/UI2, Guilherme → UI3/UI4, Leticia → API5/API6).

---

## Matriz de Rastreabilidade: HU × RF × RN

| História de Usuário                  | Requisito Funcional                     | Regra de Negócio                                                   |
| ------------------------------------ | --------------------------------------- | ------------------------------------------------------------------ |
| HU01 — Visualizar próximas consultas | RF01 — Listar consultas agendadas       | RN01 — Exibir apenas consultas futuras do usuário logado           |
| HU02 — Cadastrar nova consulta       | RF02 — Formulário de agendamento        | RN02 — Data não pode ser no passado; médico deve estar cadastrado  |
| HU03 — Receber lembrete              | RF03 — Envio de notificação             | RN03 — Lembrete enviado 24h e 1h antes da consulta                 |
| HU04 — Visualizar histórico          | RF04 — Listar consultas passadas        | RN04 — Histórico visível apenas para o cuidador vinculado ao idoso |
| HU05 — Cadastrar médicos             | RF05 — CRUD de médicos e especialidades | RN05 — CRM deve ser único no sistema                               |

---

## Matriz de Rastreabilidade: RF × Atributo de Qualidade

| Requisito Funcional     | Usabilidade          | Confiabilidade       | Desempenho | Segurança           |
| ----------------------- | -------------------- | -------------------- | ---------- | ------------------- |
| RF01 — Listar consultas | (interface clara)    | (dados consistentes) | (≤ 2s)     | (acesso restrito)   |
| RF02 — Agendamento      | (≤ 3 passos)         | (sem perda de dados) | (≤ 3s)     | (login obrigatório) |
| RF03 — Notificações     | —                    | (reenvio em falha)   | —          | —                   |
| RF04 — Histórico        | (fácil navegação)    | (completo e correto) | (≤ 2s)     | (acesso restrito)   |
| RF05 — Cadastro médico  | (formulário simples) | (sem duplicatas)     | —          | (apenas admin)      |