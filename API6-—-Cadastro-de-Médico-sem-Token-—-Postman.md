# API6 — Cadastro de Médico sem Token — Postman

## Configuração da Requisição

Método: POST

URL:

http://localhost:5000/medicos

Body: raw → JSON

## Corpo da Requisição

```json
{
  "nome": "Dr. Carlos Teste",
  "crm": "123456",
  "especialidadeId": "1"
}
```

## Resultado Obtido

A API retornou o status HTTP 401 Unauthorized.

### Resposta da API

```json
{
  "codigoErro": "NAO_AUTORIZADO",
  "mensagem": "Token inválido ou ausente",
  "status": "erro"
}
```


