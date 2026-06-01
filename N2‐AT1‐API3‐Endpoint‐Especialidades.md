# Documentação do Endpoint — Especialidades

## Endpoint

`GET /especialidades`

## Descrição

Retorna a lista de especialidades médicas cadastradas no sistema VitalityWay.

## Requisição

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |

### Body

Não se aplica para requisições GET.

## Respostas

### 200 — Especialidades listadas com sucesso

```json
{
  "dados": [
    {
      "id": "e1",
      "nome": "Cardiologia"
    },
    {
      "id": "e2",
      "nome": "Geriatria"
    },
    {
      "id": "e3",
      "nome": "Neurologia"
    }
  ],
  "mensagem": "Especialidades listadas com sucesso",
  "status": "sucesso"
}
```

### 404 — Recurso não encontrado

```json
{
  "status": "erro",
  "mensagem": "Recurso não encontrado"
}
```