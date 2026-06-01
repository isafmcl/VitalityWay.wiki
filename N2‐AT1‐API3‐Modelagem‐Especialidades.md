# Modelagem — Teste de API 3: Especialidades

Endpoint: `GET /especialidades`

Técnica: Particionamento de Equivalência

## Campo analisado: `requisição`

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Endpoint válido | URL correta | 200 — Especialidades listadas com sucesso |
| P2 | Endpoint inválido | URL incorreta | 404 — Endpoint não encontrado |

## Casos de Teste Derivados

### CT01 — Partição P1: Endpoint válido

```json
GET /especialidades
```

Resultado esperado:

`200 — Especialidades listadas com sucesso`

---

### CT02 — Partição P2: Endpoint inválido

```json
GET /especialidadess
```

Resultado esperado:

`404 — Endpoint não encontrado`