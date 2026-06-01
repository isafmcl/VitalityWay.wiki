# Implementação no Postman — Agendamento de Consulta com medico (POST /consultas)

## Configuração da Requisição

**URL:** `POST http://127.0.0.1:5000/consultas`

### Headers

| Key           | Value            |
| ------------- | ---------------- |
| Content-Type  | application/json |
| Authorization | Bearer {{token}} |

> **Nota:** O `{{token}}` é obtido ao executar o CT01 do Login. Execute sempre o teste de Login primeiro para gerar o token.

---

## CT01 — Agendamento válido

### Body (Request)

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-07-10",
  "hora": "14:30",
  "local": "UBS Centro"
}
```

### Testes (Postman - Scripts)

```
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem: Consulta agendada com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Consulta agendada com sucesso");
});
pm.test("Resposta contém ID da consulta", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("id");
});
```

---

## CT02 — Data passada

### Body (Request)

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2020-01-01",
  "hora": "10:00",
  "local": "UBS Centro"
}
```

### Testes (Postman - Scripts)

```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro: DATA_INVALIDA", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## CT03 — Data com formato inválido

### Body (Request)

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "10/07/2026",
  "hora": "10:00",
  "local": "UBS Centro"
}
```

### Testes (Postman - Scripts)

```
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Código de erro: DATA_INVALIDA", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## CT04 — Sem autorização (sem token)

### Body (Request)

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-07-10",
  "hora": "14:30",
  "local": "UBS Centro"
}
```

> Enviado **sem** o header `Authorization`.

### Testes (Postman - Scripts)

```
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Código de erro: NAO_AUTORIZADO", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("NAO_AUTORIZADO");
});
```

---

## Arquivo da coleção

A coleção completa do Postman está disponível em: `tests/api/VitalityWay_API_Tests.postman_collection.json`
