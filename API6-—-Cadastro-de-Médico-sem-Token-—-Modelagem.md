<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API6 — Cadastro de Médico sem Token — Modelagem</h1><h2>Caso de Teste</h2><p>Cadastro de médico sem autenticação.</p><h2>Objetivo</h2><p>Validar se o sistema impede o cadastro de médicos quando não é fornecido um token válido de autenticação.</p><h2>Pré-condições</h2><ul><li><p>Backend do sistema em execução.</p></li><li><p>Endpoint <code inline="">/medicos</code> disponível.</p></li><li><p>Postman instalado.</p></li></ul><h2>Massa de Teste</h2>
Campo | Valor
-- | --
nome | Dr. Carlos Teste
crm | 123456
especialidadeId | 1

<h2>Passos Executados</h2><ol><li><p>Abrir o Postman.</p></li><li><p>Criar uma requisição POST.</p></li><li><p>Informar a URL <code inline="">http://localhost:5000/medicos</code>.</p></li><li><p>Não informar token de autenticação.</p></li><li><p>Inserir os dados do médico.</p></li><li><p>Enviar a requisição.</p></li><li><p>Verificar a resposta da API.</p></li></ol><h2>Resultado Esperado</h2><p>O sistema deve bloquear a operação e retornar erro de autorização.</p></body></html><!--EndFragment-->
</body>
</html>