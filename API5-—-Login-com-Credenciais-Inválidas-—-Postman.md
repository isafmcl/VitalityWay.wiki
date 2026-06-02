# API5 — Login com Credenciais Inválidas — Postman

## Configuração da Requisição

Método: POST

URL:

http://localhost:5000/login

Body: raw → JSON

## Corpo da Requisição

```json
{
  "email": "admin@email.com",
  "senha": "senhaerrada"
}
```

## Resultado Obtido

A API retornou o status HTTP 401 Unauthorized.

### Resposta da API

```json
{
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "mensagem": "Credenciais inválidas",
  "status": "erro",
  "timestamp": "2026-06-01T22:53:47Z"
}
```

![alt](url)
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/05fad879-f8c9-4949-8080-02067bf858dc" />
