# Bem-vindo à Wiki do VitalityWay! 👴

O VitalityWay tem como objetivo facilitar o gerenciamento de consultas médicas de idosos, promovendo organização, autonomia e melhor acompanhamento da saúde.

**Equipe:** Isabelle · Guilherme · Leticia

---

## Documentação do Projeto

1. [Objetivo Geral](https://github.com/isafmcl/VitalityWay/wiki/Objetivo-Geral)
2. [Objetivos Específicos](https://github.com/isafmcl/VitalityWay/wiki/Objetivos-Espec%C3%ADficos)
3. [Regras de Negócio](https://github.com/isafmcl/VitalityWay/wiki/Regras-de-Neg%C3%B3cio)
4. [Histórias de Usuário](https://github.com/isafmcl/VitalityWay/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)
5. [Requisitos Funcionais e Critérios de Aceitação](https://github.com/isafmcl/VitalityWay/wiki/Requisitos-Funcionais-e-Crit%C3%A9rios-de-Aceita%C3%A7%C3%A3o)
6. [Plano de Qualidade](https://github.com/isafmcl/VitalityWay/wiki/Plano-de-Qualidade)

---

## Modelagem
- [Modelagem do Sistema (UML)](https://github.com/isafmcl/VitalityWay/wiki/Modelagem)
- [Modelo de Caso de Teste (template)](https://github.com/isafmcl/VitalityWay/wiki/Modelo-de-caso-de-teste)

---

## Análise de Riscos

- [FMEA](https://github.com/isafmcl/VitalityWay/wiki/FMEA)
- [Controle de Risco (ações TF)](https://github.com/isafmcl/VitalityWay/wiki/Controle-de-Risco)
- [Monitoramento: Rastreabilidade](https://github.com/isafmcl/VitalityWay/wiki/Monitoramento:-Rastreabilidade)

---

## Casos de Teste Modelados (PE · BVA · TD)

Modelagem dividida entre os integrantes por técnica de teste de caixa-preta.

**Análise de Valor de Borda (Isabelle)**
- [CT07 — Agendamento: data exatamente hoje](https://github.com/isafmcl/VitalityWay/wiki/CT07-%E2%80%94%E2%80%90-Agendamento-data-exatamente-hoje)
- [CT08 — Agendamento: data exatamente amanhã](https://github.com/isafmcl/VitalityWay/wiki/CT08-%E2%80%90-Agendamento-data-exatamente-amanha)
- [CT09 — Tamanho de fonte 16px](https://github.com/isafmcl/VitalityWay/wiki/CT09-%E2%80%90-Tamanho-de-fonte-16px)
- [CT10 — Tamanho de fonte 15px](https://github.com/isafmcl/VitalityWay/wiki/CT10-%E2%80%90-Tamanho-de-fonte-15px)
- [CT11 — Lembrete 24h antes](https://github.com/isafmcl/VitalityWay/wiki/CT11-%E2%80%90-Lembrete-24h-antes)
- [CT12 — Lembrete 23h antes](https://github.com/isafmcl/VitalityWay/wiki/CT12-%E2%80%90-Lembrete-23h-antes)

**Tabela de Decisão (Guilherme)**
- [CT13 — Login: combinações de email e senha](https://github.com/isafmcl/VitalityWay/wiki/CT13-%E2%80%90-Login-combinacoes-email-e-senha)
- [CT14 — Agendamento: combinações de campos](https://github.com/isafmcl/VitalityWay/wiki/CT14-%E2%80%90-Agendamento-combinacoes-campos-obrigatorios)
- [CT15 — Cadastro médico: combinações CRM/nome](https://github.com/isafmcl/VitalityWay/wiki/CT15-%E2%80%90-Cadastro-medico-combinacoes-CRM-e-nome)
- [CT16 — Visualização: autenticado vs não](https://github.com/isafmcl/VitalityWay/wiki/CT16-%E2%80%90-Visualizacao-usuario-autenticado-vs-nao-autenticado)
- [CT17 — Lembrete: consulta ativa vs cancelada](https://github.com/isafmcl/VitalityWay/wiki/CT17-%E2%80%90-Lembrete-consulta-ativa-vs-cancelada)
- [CT18 — Histórico: passadas/futuras/canceladas](https://github.com/isafmcl/VitalityWay/wiki/CT18-%E2%80%90-Historico-passadas-vs-futuras-vs-canceladas)

> Os casos CT01–CT06 (Partição de Equivalência) também integram a suíte de modelagem do projeto.

---

## N2 AT1 — Testes de API (Postman)

N2 AT1 — Testes de API (Postman)

**API1 — Login (Isabelle)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API1%E2%80%90Endpoint) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API1%E2%80%90Modelagem) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API1%E2%80%90Postman) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API1%E2%80%90Relatorio)

**API2 — Consulta com Médicos (Isabelle)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API2%E2%80%90Endpoint%E2%80%90Medico) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API2%E2%80%90Modelagem%E2%80%90Medico) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API2%E2%80%90Postman%E2%80%90Medico) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API2%E2%80%90Relatorio%E2%80%90Medico)

**API3 — Especialidades (Guilherme)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API3%E2%80%90Endpoint%E2%80%90Especialidades) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API3%E2%80%90Modelagem%E2%80%90Especialidades) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API3%E2%80%90Postman%E2%80%90Especialidades) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API3%E2%80%90Relatorio%E2%80%90Especialidades)

**API4 — Idosos (Guilherme)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API4%E2%80%90Endpoint%E2%80%90Idosos) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API4%E2%80%90Modelagem%E2%80%90Idosos) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API4%E2%80%90Postman%E2%80%90Idosos) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90API4%E2%80%90Relatorio%E2%80%90Idosos)

**API5 — Login com Credenciais Inválidas (Leticia)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/API5-%E2%80%94-Login-com-Credenciais-Inv%C3%A1lidas-%E2%80%94-Endpoint) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/API5-%E2%80%94-Login-com-Credenciais-Inv%C3%A1lidas-%E2%80%94-Modelagem) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/API5-%E2%80%94-Login-com-Credenciais-Inv%C3%A1lidas-%E2%80%94-Postman) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/API5-%E2%80%94-Login-com-Credenciais-Inv%C3%A1lidas-%E2%80%94-Relat%C3%B3rio)

**API6 — Cadastro de Médico sem Token (Leticia)** · [Endpoint](https://github.com/isafmcl/VitalityWay/wiki/API6-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Token-%E2%80%94-Endpoint) · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/API6-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Token-%E2%80%94-Modelagem) · [Postman](https://github.com/isafmcl/VitalityWay/wiki/API6-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Token-%E2%80%94-Postman) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/API6-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Token-%E2%80%94-Relat%C3%B3rio)

---

##  N2 AT1 — Testes de Interface (Robot Framework)

**UI1 — Login (Isabelle)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Relatorio)

**UI2 — Agendamento (Isabelle)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Relatorio)

**UI3 — Cadastro de Usuário (Guilherme)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Relatorio)

**UI4 — Cadastro de Médico (Guilherme)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Relatorio)

## 🖥️ N2 AT1 — Testes de Interface (Robot Framework)

**UI1 — Login (Isabelle)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI1%E2%80%90Relatorio)

**UI2 — Agendamento (Isabelle)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI2%E2%80%90Agendamento%E2%80%90Relatorio)

**UI3 — Cadastro de Usuário (Guilherme)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI3%E2%80%90CadastroUsuario%E2%80%90Relatorio)

**UI4 — Cadastro de Médico (Guilherme)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/N2%E2%80%90AT1%E2%80%90UI4%E2%80%90CadastroMedico%E2%80%90Relatorio)

**UI5 — Cadastro de Médico sem Autenticação (Leticia)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/UI5-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Aute-%E2%80%94-Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/UI5-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Aute-%E2%80%94-Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/UI5-%E2%80%94-Cadastro-de-M%C3%A9dico-sem-Aute-%E2%80%94-Relat%C3%B3rio)

**UI6 — Logoff com Sucesso (Leticia)** · [Modelagem](https://github.com/isafmcl/VitalityWay/wiki/UI6-%E2%80%94-Logoff-com-Sucesso-%E2%80%94-Modelagem) · [Robot](https://github.com/isafmcl/VitalityWay/wiki/UI6-%E2%80%94-Logoff-com-Sucesso-%E2%80%94-Robot) · [Relatório](https://github.com/isafmcl/VitalityWay/wiki/UI6-%E2%80%94-Logoff-com-Sucesso-%E2%80%94-Relat%C3%B3rio)