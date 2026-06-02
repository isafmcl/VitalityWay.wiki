# API6 — Cadastro de Médico sem Token — Endpoint

## Método

POST

## URL

http://localhost:5000/medicos

## Descrição

Este endpoint é responsável pelo cadastro de médicos no sistema VitalityWay.

Neste teste foi realizada uma tentativa de cadastro sem informar token de autenticação, com o objetivo de validar se o sistema bloqueia acessos não autorizados.

## Corpo da Requisição

```json
{
  "nome": "Dr. Carlos Teste",
  "crm": "123456",
  "especialidadeId": "1"
}
```

## Resposta Esperada

O sistema deve impedir o cadastro e retornar erro de autorização.

## Código de Status Esperado

401 Unauthorized
