# Documentação do Endpoint — Login

## Endpoint
`POST /login`

## Descrição
Autentica um usuário (cuidador ou administrador) no sistema VitalityWay e retorna um token de acesso usado nas demais requisições autenticadas.

## Requisição

**Headers**
| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Body**
```json
{
  "email": "string",
  "senha": "string"
}
```

## Respostas

### 200 — Login realizado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "f38123b2-97ed-414d-bdc7-ba6baf26bc6b",
    "usuario": {
      "id": "u1",
      "nome": "Ana Cuidadora",
      "perfil": "cuidador"
    }
  }
}
```

### 400 — E-mail obrigatório
```json
{
  "status": "erro",
  "mensagem": "E-mail obrigatório",
  "codigoErro": "EMAIL_OBRIGATORIO",
  "timestamp": "2026-05-29T19:14:34Z"
}
```

### 400 — E-mail inválido
```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-29T19:14:34Z"
}
```

### 400 — Senha obrigatória
```json
{
  "status": "erro",
  "mensagem": "Senha obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA",
  "timestamp": "2026-05-29T19:15:23Z"
}
```

### 401 — Credenciais inválidas
```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-29T19:15:42Z"
}
```