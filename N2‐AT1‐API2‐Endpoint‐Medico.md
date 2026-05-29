# Documentação do Endpoint — Cadastro de Médico

## Endpoint
`POST /medicos`

## Descrição
Registra um novo médico no sistema VitalityWay, vinculado a uma especialidade previamente cadastrada. Requer autenticação via token Bearer.

## Requisição

**Headers**
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

**Body**
```json
{
  "nome": "string",
  "crm": "string (6 ou 7 dígitos numéricos)",
  "especialidadeId": "string (ID de especialidade existente)"
}
```

## Respostas

### 201 — Médico cadastrado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Médico cadastrado com sucesso",
  "dados": {
    "id": "4742071e-8ea6-4c52-93c9-c93a256aff53",
    "nome": "Dr. Paulo Sauro",
    "crm": "777888",
    "especialidadeId": "e1"
  }
}
```

### 400 — Nome obrigatório
```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-05-29T20:07:47Z"
}
```

### 400 — CRM inválido
```json
{
  "status": "erro",
  "mensagem": "CRM inválido",
  "codigoErro": "CRM_INVALIDO",
  "timestamp": "2026-05-29T20:08:25Z"
}
```

### 400 — Especialidade obrigatória
```json
{
  "status": "erro",
  "mensagem": "Especialidade obrigatória",
  "codigoErro": "ESPECIALIDADE_OBRIGATORIA",
  "timestamp": "2026-05-29T20:08:46Z"
}
```

### 401 — Não autorizado
```json
{
  "status": "erro",
  "mensagem": "Token inválido ou ausente",
  "codigoErro": "NAO_AUTORIZADO"
}
```