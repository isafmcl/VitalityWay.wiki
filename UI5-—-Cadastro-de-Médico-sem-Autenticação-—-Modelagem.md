<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI5 — Cadastro de Médico sem Autenticação — Modelagem</h1><h2>Caso de Teste</h2><p>Cadastro de médico sem autenticação.</p><h2>Objetivo</h2><p>Validar se o sistema impede o cadastro de médicos quando a requisição é realizada sem um token válido de autenticação.</p><h2>Pré-condições</h2><ul><li><p>Backend do sistema em execução.</p></li><li><p>Robot Framework instalado.</p></li><li><p>RequestsLibrary instalada.</p></li></ul><h2>Massa de Teste</h2>
Campo | Valor
-- | --
nome | Dr. Carlos Teste
crm | 123456
especialidadeId | 1

<h2>Passos Executados</h2><ol><li><p>Criar uma sessão HTTP para a API.</p></li><li><p>Montar o corpo da requisição com os dados do médico.</p></li><li><p>Enviar uma requisição POST para o endpoint <code inline="">/medicos</code>.</p></li><li><p>Não informar token de autenticação.</p></li><li><p>Validar a resposta retornada pela API.</p></li></ol><h2>Resultado Esperado</h2><p>O sistema deve bloquear a operação e retornar erro de autorização.</p></body></html><!--EndFragment-->
</body>
</html>