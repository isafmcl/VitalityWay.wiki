# Análise e Controle de Risco de Produto

A FMEA (Failure Mode and Effects Analysis) identifica possíveis modos de falha no produto VitalityWay, seus efeitos, causas e ações de mitigação. A análise foca exclusivamente em falhas do **produto** (funcionalidades, interfaces e comportamentos do sistema), desconsiderando aspectos de processo, gestão ou operação.

**Referências:**
- CARPINETTI, Luiz Cesar Ribeiro. *Gestão da qualidade*. São Paulo: Atlas, 2016. ISBN 9788597006438.
- LOZADA, Gisele; AFFONSO, Ligia M. F; PEZZATTO, Alan T. *Sistema de controle da qualidade*. Porto Alegre: SAGAH, 2018. ISBN 9788595026155.

**Escala utilizada:**

- **S (Severidade):** 1 (sem impacto) a 10 (crítico)
- **O (Ocorrência):** 1 (improvável) a 10 (quase certo)
- **D (Detecção):** 1 (facilmente detectável) a 10 (praticamente indetectável)
- **RPN = S × O × D** — quanto maior, maior a prioridade de ação

---

## Tabela FMEA

| # | Função do Produto | Modo de Falha | Efeito da Falha | S | Causa Potencial | O | Controle Atual | D | RPN | Ação de Controle|
|---|---|---|---|---|---|---|---|---|---|---|
| F1 | Agendamento de consulta | Consulta não é salva após preenchimento do formulário | Idoso perde compromisso médico sem receber aviso | 9 | Falta de validação de resposta do servidor antes de confirmar ao usuário | 5 | Nenhum | 7 | 315 | Implementar confirmação visual pós-salvamento e mensagem de erro explícita em caso de falha |
| F2 | Envio de lembrete | Lembrete não é disparado 24h antes da consulta | Idoso esquece a consulta e falta ao atendimento | 8 | Falha silenciosa no serviço de notificação sem registro de erro | 4 | Nenhum | 7 | 224 | Implementar log de envio e mecanismo de reenvio automático em caso de falha |
| F3 | Autenticação (login) | Usuário não consegue autenticar mesmo com credenciais corretas | Bloqueio total de acesso ao sistema | 8 | Sessão expirada sem notificação ou bug na validação do token | 5 | Mensagem de erro genérica | 4 | 160 | Implementar mensagens de erro específicas, recuperação de senha e renovação automática de sessão |
| F4 | Visualização de consultas | Consultas de outro usuário são exibidas na tela | Violação de privacidade dos dados do idoso | 10 | Falha no filtro de sessão nas queries de banco de dados | 2 | Autenticação obrigatória | 4 | 80 | Adicionar testes de autorização por sessão e revisar todas as rotas protegidas |
| F5 | Cadastro de médico | Médico cadastrado com CRM duplicado | Dados inconsistentes; consultas vinculadas ao médico errado | 6 | Ausência de validação de unicidade do CRM no formulário | 6 | Nenhum | 5 | 180 | Adicionar validação de CRM único antes de salvar e exibir mensagem de erro ao usuário |
| F6 | Histórico de consultas | Histórico exibido de forma incompleta | Cuidador perde visibilidade do tratamento do idoso | 7 | Erro de paginação ou filtro incorreto de datas passadas | 4 | Nenhum | 6 | 168 | Implementar testes de listagem com volumes variados e validar filtro de datas |
| F7 | Cadastro de idoso | Campos obrigatórios aceitos em branco | Registro incompleto compromete identificação do idoso | 7 | Falta de validação client-side e server-side dos campos obrigatórios | 5 | Nenhum | 4 | 140 | Implementar validação dupla (front e back) com mensagens de campo obrigatório |
| F8 | Agendamento de consulta | Sistema permite agendar consulta com data no passado | Consulta inválida criada; lembrete nunca disparado | 6 | Ausência de validação de data mínima no campo de data | 6 | Nenhum | 3 | 108 | Bloquear seleção de datas anteriores ao dia atual no datepicker e validar no back-end |
| F9 | Visualização de consultas futuras | Consultas canceladas ainda aparecem na lista de próximas consultas | Usuário pode agendar novamente uma consulta já cancelada por engano | 5 | Filtro de status não aplicado na query de consultas futuras | 5 | Nenhum | 5 | 125 | Adicionar filtro de status=ativo na listagem e exibir badge de status em cada consulta |
| F10 | Interface de acessibilidade | Textos exibidos abaixo do tamanho mínimo de 16px | Idoso com dificuldade visual não consegue ler o conteúdo | 7 | Ausência de definição de tamanho mínimo de fonte nas folhas de estilo | 3 | Nenhum | 5 | 105 | Definir tamanho mínimo de fonte globalmente no CSS e realizar testes de acessibilidade visual |

---

## Prioridades de Ação (RPN Decrescente)

| Prioridade | # | Modo de Falha | RPN |
|---|---|---|---|
| 1ª | F1 | Consulta não salva sem aviso ao usuário | 315 |
| 2ª | F2 | Lembrete não disparado 24h antes | 224 |
| 3ª | F5 | CRM duplicado aceito no cadastro de médico | 180 |
| 4ª | F6 | Histórico de consultas exibido incompleto | 168 |
| 5ª | F3 | Falha de autenticação com credenciais corretas | 160 |
| 6ª | F7 | Campos obrigatórios aceitos em branco | 140 |
| 7ª | F9 | Consultas canceladas exibidas entre as futuras | 125 |
| 8ª | F8 | Agendamento com data no passado permitido | 108 |
| 9ª | F10 | Fonte abaixo do tamanho mínimo de acessibilidade | 105 |
| 10ª | F4 | Dados de outro usuário exibidos na sessão | 80 |

---

Matriz FMEA — Severidade × Ocorrência

A matriz posiciona cada modo de falha pela combinação de Severidade (eixo Y) e Ocorrência (eixo X).

> **Nota:** O RPN final leva em conta também a Detecção (D). A priorização definitiva deve seguir a tabela de RPN acima.

| S \ O |  1  |  2  |  3   |  4  |    5    |    6    |
|-------|-----|-----|------|-----|---------|---------|
|  10   |     | F4  |      |     |         |         |
|   9   |     |     |      |     | F1      |         |
|   8   |     |     |      | F2  | F3      |         |
|   7   |     |     | F10  |     | F7      | F6      |
|   6   |     |     |      |     |         | F5, F8  |
|   5   |     |     |      |     | F9      |         |

**Legenda de risco:**

- 🔴 **Alto (RPN ≥ 150):** F1, F2, F3, F5, F6 — ação imediata necessária
- 🟡 **Médio (RPN 100–149):** F7, F8, F9, F10 — planejar ação em curto prazo
- 🟢 **Baixo (RPN < 100):** F4 — monitorar

> **Nota:** O RPN final leva em conta também a Detecção (D). A priorização definitiva deve seguir a tabela de RPN acima.
