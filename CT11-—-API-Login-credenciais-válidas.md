<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CT11 — API Login credenciais válidas</h1><h2>Objetivo</h2><p>Validar a autenticação de um usuário cadastrado através do endpoint de login da API do sistema VitalityWay.</p><h2>Técnica de Teste</h2><p>Particionamento de Equivalência.</p><h3>Partições</h3>
Partição | Descrição | Resultado Esperado
-- | -- | --
P1 | Credenciais inválidas | Falha na autenticação
P2 | Campos obrigatórios ausentes | Erro de validação
P3 | Credenciais válidas | Login realizado com sucesso

<h2>Documentação do Endpoint</h2><h3>Método</h3><p>POST</p><h3>URL</h3><pre><code class="language-text">http://127.0.0.1:5000/login
</code></pre><h3>Headers</h3><pre><code class="language-text">Content-Type: application/json
</code></pre><h3>Body</h3><pre><code class="language-json">{
  "email": "cuidador@email.com",
  "senha": "12345678"
}
</code></pre><h2>Implementação no Postman</h2><ol><li><p>Abrir o Postman.</p></li><li><p>Criar uma requisição POST.</p></li><li><p>Informar a URL do endpoint.</p></li><li><p>Selecionar Body → raw → JSON.</p></li><li><p>Informar e-mail e senha válidos.</p></li><li><p>Executar a requisição.</p></li></ol><p>Script de Validação:</p><pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
</code></pre><h2>Resultado Obtido</h2><pre><code class="language-json">{
  "dados": {
    "token": "e7143d9a-a2cf-4468-8061-af349a38d1e6",
    "usuario": {
      "id": "u1",
      "nome": "Ana Cuidadora",
      "perfil": "cuidador"
    }
  },
  "mensagem": "Login realizado com sucesso",
  "status": "sucesso"
}
</code></pre><h2>Evidência</h2><p>Inserir print da execução do Postman contendo:</p><ul><li><p>Método POST</p></li><li><p>URL /login</p></li><li><p>Status 200 OK</p></li><li><p>Response Body</p></li></ul><h2>Conclusão</h2><p>O endpoint autenticou corretamente o usuário e retornou token válido para utilização dos endpoints protegidos.</p></body></html><!--EndFragment-->
</body>
</html>![alt](url)
<img width="1092" height="893" alt="image" src="https://github.com/user-attachments/assets/da9ce765-45b7-438d-8dd8-a45e469e57cf" />
