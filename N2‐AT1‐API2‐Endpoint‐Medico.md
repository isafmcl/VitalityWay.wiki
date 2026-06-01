# Documentação do Endpoint — Agendamento de Consulta com médico

## Endpoint

`POST /consultas`

## Descrição

Registra um novo agendamento de consulta no sistema VitalityWay, vinculando um idoso a um médico em uma data, hora e local. Requer autenticação via token Bearer.

## Requisição

**Headers**

| Key           | Value            |
| ------------- | ---------------- |
| Content-Type  | application/json |
| Authorization | Bearer {token}   |

**Body**

```
{
  "idosoId": "string (ID de idoso existente)",
  "medicoId": "string (ID de médico existente)",
  "data": "string (YYYY-MM-DD, hoje ou futuro)",
  "hora": "string (HH:MM)",
  "local": "string"
}
```

## Respostas

### 201 — Consulta agendada com sucesso

```
{
  "status": "sucesso",
  "mensagem": "Consulta agendada com sucesso",
  "dados": {
    "id": "a529a35f-08a9-4044-a9ef-2172b59544f2",
    "idosoId": "i1",
    "medicoId": "m1",
    "data": "2026-07-10",
    "hora": "14:30",
    "local": "UBS Centro",
    "observacoes": "",
    "status": "agendada"
  }
}
```

### 400 — Data inválida (data no passado)

```
{
  "status": "erro",
  "mensagem": "Data deve ser hoje ou no futuro",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-01T21:29:00Z"
}
```

### 400 — Data inválida (formato incorreto)

```
{
  "status": "erro",
  "mensagem": "Data deve ser hoje ou no futuro",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-01T21:31:11Z"
}
```

### 401 — Não autorizado

```
{
  "status": "erro",
  "mensagem": "Token inválido ou ausente",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-01T21:32:05Z"
}
```
