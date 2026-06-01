# Modelagem — Teste de API: Agendamento de Consulta com médico

**Endpoint:** `POST /consultas`

**Técnica: Tabela de Decisão**

## Condições analisadas

| Condição / Regra                        | CT01             | CT02                  | CT03                  | CT04                   |
| --------------------------------------- | ---------------- | --------------------- | --------------------- | ---------------------- |
| C1 — Token válido presente              | S                | S                     | S                     | **N**                  |
| C2 — Data é hoje ou no futuro           | S                | **N**                 | S                     | —                      |
| C3 — Data em formato válido (YYYY-MM-DD)| S                | S                     | **N**                 | —                      |
| **Resultado esperado**                  | **201 Agendada** | **400 Data inválida** | **400 Data inválida** | **401 Não autorizado** |

## Casos de Teste Derivados

**CT01 — Todas as condições verdadeiras (agendamento válido)**

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-07-10",
  "hora": "14:30",
  "local": "UBS Centro"
}
```

Resultado esperado: `201 — Consulta agendada com sucesso`

---

**CT02 — C2 falsa: data no passado**

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2020-01-01",
  "hora": "10:00",
  "local": "UBS Centro"
}
```

Resultado esperado: `400 — Data inválida`

---

**CT03 — C3 falsa: data em formato inválido**

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "10/07/2026",
  "hora": "10:00",
  "local": "UBS Centro"
}
```

Resultado esperado: `400 — Data inválida`

---

**CT04 — C1 falsa: requisição sem token**

```
{
  "idosoId": "i1",
  "medicoId": "m1",
  "data": "2026-07-10",
  "hora": "14:30",
  "local": "UBS Centro"
}
```

(enviado **sem** o header Authorization)

Resultado esperado: `401 — Não autorizado`
