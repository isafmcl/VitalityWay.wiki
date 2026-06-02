# API5 — Login com Credenciais Inválidas — Relatório

## Objetivo

Validar se o sistema impede a autenticação quando são informadas credenciais inválidas.

## Resultado Esperado

O sistema deve bloquear o acesso e retornar mensagem de erro para credenciais inválidas.

## Resultado Obtido

Durante a execução do teste, foi enviada uma requisição POST para o endpoint `/login`, utilizando o e-mail `admin@email.com` e a senha incorreta `senhaerrada`.

A API retornou o status HTTP 401 Unauthorized e a mensagem "Credenciais inválidas".

## Conclusão

Teste aprovado. O sistema apresentou o comportamento esperado ao impedir o acesso de um usuário com senha incorreta, garantindo maior segurança no processo de autenticação.

![alt](url) 
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/0171eea6-2caa-4986-b5af-d461ccf11ce0" />
