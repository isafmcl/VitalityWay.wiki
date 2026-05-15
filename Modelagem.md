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

Template utilizado: [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste)

---

## Partição de Equivalência

| ID | Caso de Teste | Tipo |
|---|---|---|
| [CT-PE-01](CT-PE-01) | Cadastro de idoso — classes válidas e inválidas | Aceite (T1, T2) |
| [CT-PE-02](CT-PE-02) | Agendamento de consulta — dados válidos e inválidos | Aceite (T3) |
| [CT-PE-03](CT-PE-03) | Login — credenciais válidas e inválidas | Aceite (T9) |
| [CT-PE-04](CT-PE-04) | Validação de CRM duplicado no cadastro de médico | Controle de Falha (TF5) |
| [CT-PE-05](CT-PE-05) | Campos obrigatórios em branco no cadastro de idoso | Controle de Falha (TF7) |
| [CT-PE-06](CT-PE-06) | Autenticação com token expirado | Controle de Falha (TF3) |

---

## Análise de Valor de Borda

| ID | Caso de Teste | Tipo |
|---|---|---|
| [CT-VB-01](CT-VB-01) | Agendamento — limite de data (hoje, ontem, amanhã) | Aceite (T4) |
| [CT-VB-02](CT-VB-02) | Lembrete — janela de 24h (exato, antes, depois) | Aceite (T5) |
| [CT-VB-03](CT-VB-03) | Acessibilidade — tamanho mínimo de fonte (15px, 16px, 17px) | Aceite (T10) |
| [CT-VB-04](CT-VB-04) | Bloqueio de data passada — valores de borda via interface e API | Controle de Falha (TF8) |
| [CT-VB-05](CT-VB-05) | Disparo de lembrete — limites de antecedência | Controle de Falha (TF2) |
| [CT-VB-06](CT-VB-06) | Fonte mínima em diferentes viewports | Controle de Falha (TF10) |

---

## Tabela de Decisão

| ID | Caso de Teste | Tipo |
|---|---|---|
| [CT-TD-01](CT-TD-01) | Agendamento — combinações de campos obrigatórios | Aceite (T3) |
| [CT-TD-02](CT-TD-02) | Listagem de consultas futuras — combinações de status e data | Aceite (T6, T8) |
| [CT-TD-03](CT-TD-03) | Histórico — combinações de datas e status | Aceite (T7) |
| [CT-TD-04](CT-TD-04) | Salvamento de consulta — combinações de resposta do servidor | Controle de Falha (TF1) |
| [CT-TD-05](CT-TD-05) | Filtragem de consultas canceladas — combinações de status | Controle de Falha (TF9) |
| [CT-TD-06](CT-TD-06) | Isolamento de sessão — combinações de usuário e consulta | Controle de Falha (TF4) |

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
