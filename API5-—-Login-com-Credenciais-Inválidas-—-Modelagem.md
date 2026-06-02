# API5 — Login com Credenciais Inválidas — Modelagem

## Caso de Teste

Login com credenciais inválidas.

## Objetivo

Validar se o sistema impede a autenticação quando o usuário informa uma senha incorreta.

## Pré-condições

- Backend do sistema em execução.
- Endpoint `/login` disponível.
- Usuário previamente cadastrado no sistema.

## Massa de Teste

| Campo | Valor |
|---------|---------|
| email | admin@email.com |
| senha | senhaerrada |

## Passos Executados

1. Abrir o Postman.
2. Criar uma requisição do tipo POST.
3. Informar a URL `http://localhost:5000/login`.
4. Inserir o corpo da requisição com e-mail válido e senha incorreta.
5. Enviar a requisição.
6. Verificar a resposta retornada pela API.

## Resultado Esperado

O sistema deve impedir a autenticação e retornar mensagem informando que as credenciais são inválidas.