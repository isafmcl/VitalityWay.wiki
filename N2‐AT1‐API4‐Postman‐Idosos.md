# Implementação no Postman — Idosos (GET /idosos)

## Configuração da Requisição

URL: `GET http://127.0.0.1:5000/idosos`

### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |

Autenticação: Não aplicável

---

## CT01 — Listagem de idosos

### Requisição

```http
GET /idosos
```

### Testes (Postman - Scripts)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});

pm.test("Lista retornada", function () {
    var json = pm.response.json();
    pm.expect(json).to.have.property("dados");
});
```

---

> Coleção Postman utilizada durante a execução dos testes.