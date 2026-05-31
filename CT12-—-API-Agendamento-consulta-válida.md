<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CT12 — API Agendamento consulta válida</h1><h2>Objetivo</h2><p>Validar o agendamento de consultas médicas através da API do sistema VitalityWay.</p><h2>Técnica de Teste</h2><p>Particionamento de Equivalência.</p><h3>Partições</h3>
Partição | Descrição | Resultado Esperado
-- | -- | --
P1 | Usuário não autenticado | Não autorizado
P2 | Dados inválidos | Erro de validação
P3 | Dados válidos | Consulta agendada com sucesso

<hr><h2>Caso de Teste Executado</h2><h3>CT01 — Agendamento com dados válidos</h3><h3>Dados utilizados</h3><pre><code class="language-json">{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-06-15",
  "hora": "14:00",
  "local": "Hospital Central",
  "observacoes": "Consulta de rotina"
}
</code></pre><h3>Resultado Esperado</h3><p>Consulta agendada com sucesso.</p><hr><h2>Documentação da API</h2><h3>Endpoint</h3><pre><code class="language-http">POST /consultas
</code></pre><h3>URL</h3><pre><code class="language-http">http://127.0.0.1:5000/consultas
</code></pre><h3>Headers</h3><pre><code class="language-text">Content-Type: application/json
Authorization: Bearer Token
</code></pre><h3>Body</h3><pre><code class="language-json">{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-06-15",
  "hora": "14:00",
  "local": "Hospital Central",
  "observacoes": "Consulta de rotina"
}
</code></pre><h3>Resposta de Sucesso</h3><p>Status HTTP:</p><pre><code class="language-text">201 Created
</code></pre><p>Exemplo:</p><pre><code class="language-json">{
  "dados": {
    "data": "2026-06-15",
    "hora": "14:00",
    "id": "208ec9ca-f138-41ce-8184-54bda20c5ebc",
    "idosoId": "i1",
    "local": "Hospital Central",
    "medicoId": "m1",
    "observacoes": "Consulta de rotina",
    "status": "agendada"
  },
  "mensagem": "Consulta agendada com sucesso",
  "status": "sucesso"
}
</code></pre><hr><h2>Implementação no Postman</h2><h3>Método</h3><pre><code class="language-text">POST
</code></pre><h3>URL</h3><pre><code class="language-text">http://127.0.0.1:5000/consultas
</code></pre><h3>Autenticação</h3><p>Bearer Token obtido através do endpoint:</p><pre><code class="language-text">POST /login
</code></pre><h3>Script de Validação</h3><pre><code class="language-javascript">pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta agendada com sucesso");
});
</code></pre><hr><h2>Resultado da Execução</h2><h3>Resultado Obtido</h3><pre><code class="language-json">{
  "dados": {
    "data": "2026-06-15",
    "hora": "14:00",
    "id": "208ec9ca-f138-41ce-8184-54bda20c5ebc",
    "idosoId": "i1",
    "local": "Hospital Central",
    "medicoId": "m1",
    "observacoes": "Consulta de rotina",
    "status": "agendada"
  },
  "mensagem": "Consulta agendada com sucesso",
  "status": "sucesso"
}
</code></pre><h3>Status</h3><p>✅ APROVADO</p><h3>Evidência</h3><p>Inserir print da execução no Postman contendo:</p><ul><li><p>URL da requisição;</p></li><li><p>Header Authorization com Bearer Token;</p></li><li><p>Body enviado;</p></li><li><p>Status HTTP 201 Created;</p></li><li><p>Response Body retornado pela API.</p></li></ul><hr><h2>Conclusão</h2><p>O endpoint POST /consultas apresentou comportamento conforme esperado. A API validou os dados enviados, registrou a consulta médica e retornou a mensagem de sucesso juntamente com os dados da consulta criada.</p></body></html><!--EndFragment-->
</body>
</html>![alt](url)
<img width="1105" height="957" alt="image" src="https://github.com/user-attachments/assets/425a3817-d12f-451e-a9be-822989554e0b" />
