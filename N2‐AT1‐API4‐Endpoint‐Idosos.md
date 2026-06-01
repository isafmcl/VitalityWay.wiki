# Documentação do Endpoint — Idosos

## Endpoint

`GET /idosos`

## Descrição

Retorna a lista de idosos cadastrados no sistema VitalityWay.

## Requisição

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |

### Body

Não se aplica para requisições GET.

## Respostas

### 200 — Idosos listados com sucesso

```json
{
  "dados": [
    {
      "dataNascimento": "1945-03-12",
      "id": "i1",
      "nome": "Maria Aparecida"
    },
    {
      "dataNascimento": "1938-07-20",
      "id": "i2",
      "nome": "José Ferreira"
    }
  ],
  "mensagem": "Idosos listados com sucesso",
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