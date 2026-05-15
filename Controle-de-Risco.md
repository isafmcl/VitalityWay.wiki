# Controle de Risco

Esta página descreve as ações de controle baseadas em **testes** para cada modo de falha identificado na [Análise e Controle de Risco de Produto](Análise-e-Controle-de-Risco-de-Produto). Cada ação inclui uma descrição sucinta do teste e a referência ao modo de falha controlado.

---

### TF1 — Teste de confirmação de salvamento de consulta
**Modo de falha controlado:** F1 — Consulta não é salva após preenchimento do formulário

Simular o preenchimento completo do formulário de agendamento e interceptar a resposta do servidor (sucesso e erro) para verificar se o sistema exibe mensagem correta em ambos os casos. Validar que nenhuma consulta é dada como salva sem confirmação real do banco de dados.

---

### TF2 — Teste de disparo de lembrete 24h antes da consulta
**Modo de falha controlado:** F2 — Lembrete não é disparado 24h antes da consulta

Criar uma consulta com data/hora configurada para exatamente 24h no futuro e verificar se o serviço de notificação dispara o lembrete dentro da janela esperada. Verificar se o log de envio é registrado e se há tentativa de reenvio em caso de falha simulada.

---

### TF3 — Teste de autenticação com token expirado
**Modo de falha controlado:** F3 — Usuário não consegue autenticar mesmo com credenciais corretas

Forçar a expiração do token de sessão e tentar realizar uma ação autenticada, verificando se o sistema redireciona para o login com mensagem explicativa (não genérica). Validar também o fluxo completo de recuperação de senha.

---

### TF4 — Teste de isolamento de dados por sessão
**Modo de falha controlado:** F4 — Consultas de outro usuário são exibidas na tela

Autenticar dois usuários distintos em sessões separadas e verificar que cada um visualiza apenas suas próprias consultas. Tentar acessar diretamente a URL de uma consulta de outro usuário — o sistema deve retornar erro 403, sem expor dados alheios.

---

### TF5 — Teste de validação de CRM duplicado
**Modo de falha controlado:** F5 — Médico cadastrado com CRM duplicado

Cadastrar um médico com determinado CRM e, em seguida, tentar cadastrar outro médico com o mesmo CRM. O sistema deve bloquear o segundo cadastro e exibir mensagem de erro indicando que o CRM já está em uso, sem persistir o registro duplicado.

---

### TF6 — Teste de completude do histórico de consultas
**Modo de falha controlado:** F6 — Histórico exibido de forma incompleta

Cadastrar um conjunto conhecido de consultas passadas (por exemplo, 20 registros) e verificar se todas aparecem na tela de histórico, sem registros omitidos por erro de paginação ou filtro. Cobrir múltiplas páginas de resultados quando aplicável.

---

### TF7 — Teste de validação de campos obrigatórios no cadastro de idoso
**Modo de falha controlado:** F7 — Campos obrigatórios aceitos em branco

Tentar submeter o formulário de cadastro de idoso com cada campo obrigatório em branco (individualmente e em conjunto). O sistema deve bloquear o envio e exibir mensagem específica por campo, tanto no front-end quanto via requisição direta ao back-end.

---

### TF8 — Teste de bloqueio de data passada no agendamento
**Modo de falha controlado:** F8 — Sistema permite agendar consulta com data no passado

Tentar agendar uma consulta com datas anteriores ao dia atual, tanto via interface (datepicker) quanto via requisição direta à API. O sistema deve rejeitar a operação em ambos os casos e exibir mensagem informando que a data deve ser futura.

---

### TF9 — Teste de exibição de consultas ativas na lista de futuras
**Modo de falha controlado:** F9 — Consultas canceladas aparecem na lista de consultas futuras

Agendar uma consulta futura, cancelá-la e verificar que ela desaparece imediatamente da lista de próximas consultas. Confirmar que apenas consultas com status ativo são exibidas, enquanto canceladas aparecem apenas no histórico com o badge correspondente.

---

### TF10 — Teste de tamanho mínimo de fonte na interface
**Modo de falha controlado:** F10 — Textos exibidos abaixo do tamanho mínimo de 16px

Inspecionar as folhas de estilo e renderização das principais telas (login, lista de consultas, agendamento, histórico) para verificar que nenhum texto informativo é exibido abaixo de 16px. Inclui verificação em diferentes tamanhos de tela (responsividade).
