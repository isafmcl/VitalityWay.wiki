# Implementação no Postman — Login (POST /login)

## Configuração da Requisição
**URL:** `POST http://localhost:5000/login`

**Headers**
| Key | Value |
|-----|-------|
| Content-Type | application/json |

**Autenticação:** Não aplicável

---

## CT01 — Login com credenciais válidas

**Body (Request)**
```json
{
  "email": "cuidador@email.com",
  "senha": "12345678"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
pm.test("Resposta contém token", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("token");
});
```

---

## CT02 — E-mail vazio

**Body (Request)**
```json
{
  "email": "",
  "senha": "12345678"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: E-mail obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail obrigatório");
});
```

---

## CT03 — E-mail inválido

**Body (Request)**
```json
{
  "email": "naoehmail",
  "senha": "12345678"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: E-mail inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail inválido");
});
```

---

## CT04 — Senha vazia

**Body (Request)**
```json
{
  "email": "cuidador@email.com",
  "senha": ""
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem: Senha obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha obrigatória");
});
```

---

## CT05 — Credenciais inválidas

**Body (Request)**
```json
{
  "email": "cuidador@email.com",
  "senha": "senhaerrada"
}
```

**Testes (Postman - Scripts)**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem: Credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

> **Coleção Postman:** `tests/api/VitalityWay_API_Tests.postman_collection.json` no repositório

