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

> <img width="779" height="491" alt="Image" src="https://github.com/user-attachments/assets/9f2d9b01-342e-4fea-9b5b-ed99e3f7539e" />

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
