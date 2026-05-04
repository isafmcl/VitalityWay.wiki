# FMEA — Análise de Modos de Falha e Efeitos

A FMEA (Failure Mode and Effects Analysis) identifica possíveis falhas no sistema
VitalityWay, seus efeitos, causas e as ações de mitigação planejadas.

**Escala utilizada:**
- **S (Severidade):** 1 (baixa) a 10 (crítica)
- **O (Ocorrência):** 1 (improvável) a 10 (quase certo)
- **D (Detecção):** 1 (fácil de detectar) a 10 (difícil de detectar)
- **RPN = S × O × D** (quanto maior, maior a prioridade de ação)

---

| # | Função/Processo | Modo de Falha | Efeito da Falha | S | Causa Potencial | O | Controle Atual | D | RPN | Ação Recomendada |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Agendamento de consulta | Consulta não é salva | Idoso perde compromisso médico | 9 | Falha de conexão durante o envio | 5 | Nenhum | 7 | 315 | Implementar salvamento automático (draft) e confirmação visual |
| 2 | Envio de lembrete | Lembrete não é enviado | Idoso esquece a consulta | 8 | Falha no serviço de notificação | 4 | Nenhum | 6 | 192 | Adicionar log de lembretes e reenvio automático em falha |
| 3 | Login | Usuário não consegue autenticar | Bloqueio total de acesso | 8 | Senha incorreta ou sessão expirada | 5 | Mensagem de erro genérica | 4 | 160 | Implementar "esqueci minha senha" e mensagens de erro claras |
| 4 | Visualização de consultas | Consultas de outro usuário são exibidas | Violação de privacidade | 10 | Falha no controle de acesso por sessão | 2 | Autenticação obrigatória | 3 | 60 | Testes de autorização e revisão de código nas rotas protegidas |
| 5 | Cadastro de médico | Médico cadastrado com dados duplicados | Sistema com informações inconsistentes | 5 | Falta de validação de unicidade | 6 | Nenhum | 5 | 150 | Adicionar validação de CRM único antes de salvar |
| 6 | Histórico de consultas | Histórico exibido incompleto | Cuidador perde visibilidade do tratamento | 7 | Erro de paginação ou filtro | 4 | Nenhum | 6 | 168 | Testes de listagem com volume de dados variado |

---

## Prioridades de Ação (RPN > 150)

1. **RPN 315** — Agendamento sem confirmação de salvamento → prioridade máxima
2. **RPN 192** — Falha no envio de lembretes
3. **RPN 168** — Histórico de consultas incompleto
4. **RPN 160** — Falha de autenticação
5. **RPN 150** — Duplicação de médicos no cadastro