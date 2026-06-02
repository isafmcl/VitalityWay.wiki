# API5 — Login com Credenciais Inválidas — Endpoint

## Método

POST

## URL

http://localhost:5000/login

## Descrição

Este endpoint é responsável por autenticar usuários no sistema VitalityWay.

Neste teste, foi realizada uma tentativa de login utilizando um e-mail válido e uma senha incorreta, com o objetivo de validar se o sistema bloqueia corretamente o acesso com credenciais inválidas.

## Corpo da Requisição

```json
{
  "email": "admin@email.com",
  "senha": "senhaerrada"
}