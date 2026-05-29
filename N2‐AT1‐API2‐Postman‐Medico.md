# Implementação no Postman — Cadastro de Médico (POST /medicos)

## Configuração da Requisição
**URL:** `POST http://localhost:8080/medicos`

**Headers**
| Key | Value |
|-----|-------|
| Content-Type | application/json |
| Authorization | Bearer {{token}} |

> **Nota:** O `{{token}}` é obtido ao executar o CT01 do Login. Execute sempre o teste de Login primeiro para gerar o token.

---

## CT01 — Cadastro válido

**Body (Request)**
```json
{
  "nome": "Dr. Paulo Sauro",
  "crm": "777888",
  "especialidadeId": "e1"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem: Médico cadastrado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Médico cadastrado com sucesso");
});
pm.test("Resposta contém ID do médico", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("id");
});
```

---

## CT02 — Nome vazio

**Body (Request)**
```json
{
  "nome": "",
  "crm": "777888",
  "especialidadeId": "e1"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: Nome obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome obrigatório");
});
```

---

## CT03 — CRM inválido (com letras)

**Body (Request)**
```json
{
  "nome": "Dr. Teste",
  "crm": "AB1234",
  "especialidadeId": "e1"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: CRM inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("CRM inválido");
});
```

---

## CT04 — Especialidade vazia

**Body (Request)**
```json
{
  "nome": "Dr. Teste",
  "crm": "777999",
  "especialidadeId": ""
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: Especialidade obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Especialidade obrigatória");
});
```

---

## Arquivo da coleção
A coleção completa do Postman está disponível em:
`tests/api/VitalityWay_API_Tests.postman_collection.json`