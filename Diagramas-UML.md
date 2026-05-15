# Diagramas UML

Esta página apresenta a modelagem do VitalityWay por meio de diagramas UML, descrevendo o comportamento e a estrutura do sistema.


## 1. Diagrama de Casos de Uso

📎 <img width="988" height="571" alt="Image" src="https://github.com/user-attachments/assets/c92748ad-3b22-45a8-8800-6d9093f9c7e4" /> 

O diagrama representa os principais atores e suas interações com o sistema.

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
---

## 2. Diagrama de Classes

📎 <img width="961" height="501" alt="Image" src="https://github.com/user-attachments/assets/23d884b1-f0b0-44ad-bd98-1b11717169bb" />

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

---

## 3. Diagrama de Sequência — Agendamento de Consulta

📎 <img width="371" height="766" alt="Image" src="https://github.com/user-attachments/assets/999f016f-33b7-4424-8c6b-176657aafc75" />
**Fluxo principal:**

1. Cuidador acessa a tela de agendamento
2. Sistema exibe formulário
3. Cuidador preenche dados (data, hora, médico)
4. Sistema valida os dados (data futura, médico existente)
5. Sistema salva a consulta no banco
6. Sistema agenda o envio de lembretes (24h e 1h antes)
7. Sistema exibe confirmação ao usuário

---

## 4. Diagrama de Atividades — Recebimento de Lembrete

📎 

<img width="931" height="581" alt="Image" src="https://github.com/user-attachments/assets/09bfd0a6-1b11-4562-a2a3-2b8b623c2e3d" />
**Fluxo:**

1. Sistema verifica consultas agendadas para as próximas 24h
2. Para cada consulta encontrada:
   - Verifica se o lembrete já foi enviado
   - Se não: envia notificação ao usuário e registra no log
   - Se sim: ignora
3. Processo se repete para lembretes de 1h
