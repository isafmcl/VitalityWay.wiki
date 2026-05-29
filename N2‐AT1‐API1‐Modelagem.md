# Modelagem — Teste de API 1: Login

**Endpoint:** `POST /login`

**Técnica: Particionamento de Equivalência**

## Campo analisado: `email`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail vazio | Campo email não preenchido | 400 — E-mail obrigatório |
| P2 | E-mail inválido | Sem formato de e-mail válido (sem @) | 400 — E-mail inválido |
| P3 | E-mail válido, senha errada | E-mail correto mas senha incorreta | 401 — Credenciais inválidas |
| P4 | E-mail e senha válidos | Ambos corretos e existentes no sistema | 200 — Login realizado com sucesso |

## Campo analisado: `senha`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Senha vazia | Campo senha não preenchido | 400 — Senha obrigatória |
| P2 | Senha preenchida e incorreta | Senha diferente da cadastrada | 401 — Credenciais inválidas |
| P3 | Senha correta | Senha cadastrada no sistema | 200 — Login realizado com sucesso |

## Casos de Teste Derivados

**CT01 — Partição P4/P3: Credenciais válidas**
```json
{
  "email": "cuidador@email.com",
  "senha": "12345678"
}
```
Resultado esperado: `200 — Login realizado com sucesso`

---

**CT02 — Partição P1 (email): E-mail vazio**
```json
{
  "email": "",
  "senha": "12345678"
}
```
Resultado esperado: `400 — E-mail obrigatório`

---

**CT03 — Partição P2 (email): E-mail inválido**
```json
{
  "email": "naoehmail",
  "senha": "12345678"
}
```
Resultado esperado: `400 — E-mail inválido`

---

**CT04 — Partição P1 (senha): Senha vazia**
```json
{
  "email": "cuidador@email.com",
  "senha": ""
}
```
Resultado esperado: `400 — Senha obrigatória`

---

**CT05 — Partição P3 (email) + P2 (senha): Credenciais inválidas**
```json
{
  "email": "cuidador@email.com",
  "senha": "senhaerrada"
}
```
Resultado esperado: `401 — Credenciais inválidas`


<img width="1053" height="562" alt="image" src="https://github.com/user-attachments/assets/e7b49724-c5b1-41d3-b366-39d7e8db4d89" />
<img width="311" height="395" alt="image" src="https://github.com/user-attachments/assets/7ad4ff5f-d4bc-4705-a1c8-0053995e78b3" />

