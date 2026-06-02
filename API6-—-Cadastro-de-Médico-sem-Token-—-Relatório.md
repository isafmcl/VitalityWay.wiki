# API6 — Cadastro de Médico sem Token — Relatório

## Objetivo

Validar se o sistema impede o cadastro de médicos quando a requisição é realizada sem autenticação.

## Resultado Esperado

O sistema deve bloquear a operação e retornar mensagem informando que o usuário não está autorizado.

## Resultado Obtido

Durante a execução do teste foi enviada uma requisição POST para o endpoint `/medicos` sem fornecer token de autenticação.

A API retornou o status HTTP 401 Unauthorized e a mensagem "Token inválido ou ausente".

## Conclusão

Teste aprovado. O sistema bloqueou corretamente a tentativa de cadastro sem autenticação válida, garantindo que apenas usuários autorizados possam realizar essa operação.
![alt](url)
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/ada7d286-0314-4e13-af68-5694d9a6626a" />
