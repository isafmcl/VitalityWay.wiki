# Modelagem — Teste de API 2: Cadastro de Médico

**Endpoint:** `POST /medicos`

**Técnica: Tabela de Decisão**

## Condições analisadas

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|:----:|:----:|:----:|:----:|
| C1 — Nome preenchido | S | **N** | S | S |
| C2 — CRM válido (6–7 dígitos numéricos) | S | S | **N** | S |
| C3 — Especialidade informada | S | S | S | **N** |
| **Resultado esperado** | **201 Cadastrado** | **400 Nome obrigatório** | **400 CRM inválido** | **400 Especialidade obrigatória** |

## Casos de Teste Derivados

**CT01 — Todas as condições verdadeiras (cadastro válido)**
```json
{
  "nome": "Dr. Paulo Sauro",
  "crm": "777888",
  "especialidadeId": "e1"
}
```
Resultado esperado: `201 — Médico cadastrado com sucesso`

---

**CT02 — C1 falsa: nome vazio**
```json
{
  "nome": "",
  "crm": "777888",
  "especialidadeId": "e1"
}
```
Resultado esperado: `400 — Nome obrigatório`

---

**CT03 — C2 falsa: CRM com letras**
```json
{
  "nome": "Dr. Teste",
  "crm": "AB1234",
  "especialidadeId": "e1"
}
```
Resultado esperado: `400 — CRM inválido`

---

**CT04 — C3 falsa: especialidade vazia**
```json
{
  "nome": "Dr. Teste",
  "crm": "777999",
  "especialidadeId": ""
}
```
Resultado esperado: `400 — Especialidade obrigatória`