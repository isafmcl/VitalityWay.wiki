# Modelagem — Teste de API 4: Idosos

Endpoint: `GET /idosos`

Técnica: Particionamento de Equivalência

## Campo analisado: `requisição`

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Endpoint válido | URL correta | 200 — Idosos listados com sucesso |
| P2 | Endpoint inválido | URL incorreta | 404 — Endpoint não encontrado |

## Casos de Teste Derivados

### CT01 — Partição P1: Endpoint válido

```json
GET /idosos
```

Resultado esperado:

`200 — Idosos listados com sucesso`

---

### CT02 — Partição P2: Endpoint inválido

```json
GET /idososs
```

Resultado esperado:

`404 — Endpoint não encontrado`