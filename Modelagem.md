# Modelagem do Sistema

Esta página apresenta a modelagem do VitalityWay por meio de diagramas UML,
descrevendo o comportamento e a estrutura do sistema.

---

## 1. Diagrama de Casos de Uso

O diagrama abaixo representa os principais atores e suas interações com o sistema.

**Atores:**
- **Idoso** — visualiza consultas e recebe lembretes
- **Cuidador** — agenda, edita e visualiza o histórico de consultas
- **Administrador** — gerencia médicos e especialidades
# Modelagem

Esta página centraliza os links para todos os casos de teste do VitalityWay, organizados por técnica de caixa preta.

---

## Partição de Equivalência
- https://github.com/isafmcl/VitalityWay/wiki/CT01-%E2%80%90-Cadastro-de-idoso-dados-validos
- https://github.com/isafmcl/VitalityWay/wiki/CT02-%E2%80%90-Cadastro-de-idoso-campos-em-branco
- https://github.com/isafmcl/VitalityWay/wiki/CT03-%E2%80%94-Login-credenciais-validas
- https://github.com/isafmcl/VitalityWay/wiki/CT04-%E2%80%94%E2%80%90-Login-senha-incorreta
- https://github.com/isafmcl/VitalityWay/wiki/CT05-%E2%80%94-Agendamento-data-futura-valida
- https://github.com/isafmcl/VitalityWay/wiki/CT06-%E2%80%94--Agendamento-data-no-passado
## Análise de Valor de Borda
- https://github.com/isafmcl/VitalityWay/wiki/CT07-%E2%80%94%E2%80%90-Agendamento-data-exatamente-hoje
- https://github.com/isafmcl/VitalityWay/wiki/CT08-%E2%80%90-Agendamento-data-exatamente-amanha
- https://github.com/isafmcl/VitalityWay/wiki/CT09-%E2%80%90-Tamanho-de-fonte-16px
- https://github.com/isafmcl/VitalityWay/wiki/CT10-%E2%80%90-Tamanho-de-fonte-15px
- https://github.com/isafmcl/VitalityWay/wiki/CT11-%E2%80%90-Lembrete-24h-antes
- https://github.com/isafmcl/VitalityWay/wiki/CT12-%E2%80%90-Lembrete-23h-antes)

## Tabela de Decisão
- https://github.com/isafmcl/VitalityWay/wiki/CT13-%E2%80%90-Login-combinacoes-email-e-senha
- https://github.com/isafmcl/VitalityWay/wiki/CT14-%E2%80%90-Agendamento-combinacoes-campos-obrigatorios
- https://github.com/isafmcl/VitalityWay/wiki/CT15-%E2%80%90-Cadastro-medico-combinacoes-CRM-e-nome
- https://github.com/isafmcl/VitalityWay/wiki/CT16-%E2%80%90-Visualizacao-usuario-autenticado-vs-nao-autenticado
- https://github.com/isafmcl/VitalityWay/wiki/CT17-%E2%80%90-Lembrete-consulta-ativa-vs-cancelada
- https://github.com/isafmcl/VitalityWay/wiki/CT18-%E2%80%90-Historico-passadas-vs-futuras-vs-canceladas

**Casos de Uso principais:**
- UC01: Visualizar consultas agendadas
- UC02: Cadastrar consulta
- UC03: Editar consulta
- UC04: Cancelar consulta
- UC05: Receber lembrete de consulta
- UC06: Visualizar histórico de consultas
- UC07: Cadastrar médico
- UC08: Cadastrar especialidade
- UC09: Fazer login
- UC10: Recuperar senha

> <img width="733" height="601" alt="Image" src="https://github.com/user-attachments/assets/b7202c71-90e1-4499-8266-e0f75664a8b8" />

---

## 2. Diagrama de Classes

As principais classes do sistema são:

| Classe | Atributos | Métodos |
|---|---|---|
| **Usuario** | id, nome, email, senha, perfil (idoso/cuidador/admin) | login(), logout(), recuperarSenha() |
| **Consulta** | id, data, hora, local, status, observacoes | agendar(), cancelar(), editar() |
| **Medico** | id, nome, crm, especialidade | cadastrar(), listar() |
| **Especialidade** | id, nome | cadastrar(), listar() |
| **Lembrete** | id, consultaId, tipo (24h/1h), enviado | enviar(), registrarLog() |
| **Historico** | id, usuarioId, consultas[] | listar(), filtrar() |

**Relacionamentos:**
- `Usuario` 1 — N `Consulta`
- `Consulta` N — 1 `Medico`
- `Medico` N — 1 `Especialidade`
- `Consulta` 1 — N `Lembrete`

> <img width="721" height="415" alt="Image" src="https://github.com/user-attachments/assets/08eadc33-b1e5-423a-98da-49eb061cdc6b" />

---

## 3. Diagrama de Sequência — Agendamento de Consulta

**Fluxo principal:**

1. Cuidador acessa a tela de agendamento
2. Sistema exibe formulário
3. Cuidador preenche dados (data, hora, médico)
4. Sistema valida os dados (data futura, médico existente)
5. Sistema salva a consulta no banco
6. Sistema agenda o envio de lembretes (24h e 1h antes)
7. Sistema exibe confirmação ao usuário

> <img width="641" height="501" alt="Image" src="https://github.com/user-attachments/assets/386dac5a-c6f7-4d4e-8ae5-e0ea1e67bc03" />

---

## 4. Diagrama de Atividades — Recebimento de Lembrete

**Fluxo:**

1. Sistema verifica consultas agendadas para as próximas 24h
2. Para cada consulta encontrada:
   - Verifica se o lembrete já foi enviado
   - Se não: envia notificação ao usuário e registra no log
   - Se sim: ignora
3. Processo se repete para lembretes de 1h

> <img width="583" height="827" alt="Image" src="https://github.com/user-attachments/assets/1b4cd61b-566f-4eb3-89eb-0e3a64841fe4" />

---
