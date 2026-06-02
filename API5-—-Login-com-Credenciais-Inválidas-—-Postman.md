# API5 — Login com Credenciais Inválidas — Postman

## Configuração da Requisição

**Método:** POST

**URL:**

http://localhost:5000/login

**Body:** raw → JSON

## Corpo da Requisição

```json
{
  "email": "admin@email.com",
  "senha": "senhaerrada"
}