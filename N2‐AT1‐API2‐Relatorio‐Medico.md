# Relatório de Execução — Teste de API 2: Cadastro de Médico

## Endpoint testado
`POST /medicos`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 29/05/2026 |

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos
- **Resultado esperado:** 201 — Médico cadastrado com sucesso
- **Resultado obtido:** 201 — Médico cadastrado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Médico cadastrado com sucesso",
  "dados": {
    "id": "4742071e-8ea6-4c52-93c9-c93a256aff53",
    "nome": "Dr. Paulo Sauro",
    "crm": "777888",
    "especialidadeId": "e1"
  }
}
```

---

### CT02 — Nome vazio
- **Resultado esperado:** 400 — Nome obrigatório
- **Resultado obtido:** 400 — Nome obrigatório
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-05-29T20:07:47Z"
}
```

---

### CT03 — CRM com letras
- **Resultado esperado:** 400 — CRM inválido
- **Resultado obtido:** 400 — CRM inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "CRM inválido",
  "codigoErro": "CRM_INVALIDO",
  "timestamp": "2026-05-29T20:08:25Z"
}
```

---

### CT04 — Especialidade não informada
- **Resultado esperado:** 400 — Especialidade obrigatória
- **Resultado obtido:** 400 — Especialidade obrigatória
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Especialidade obrigatória",
  "codigoErro": "ESPECIALIDADE_OBRIGATORIA",
  "timestamp": "2026-05-29T20:08:46Z"
}
```

---

## Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão
Os quatro casos de teste derivados da Tabela de Decisão foram executados com sucesso, confirmando que o endpoint `POST /medicos` valida corretamente cada campo obrigatório de forma independente, conforme esperado pela modelagem.

<img width="800" height="531" alt="image" src="https://github.com/user-attachments/assets/20b6e6b5-6947-4fe0-a33f-6dd054d52e18" />
<img width="881" height="383" alt="image" src="https://github.com/user-attachments/assets/0782eb22-4e7e-46a8-a551-69a686b3f9c1" />
<img width="902" height="436" alt="image" src="https://github.com/user-attachments/assets/cc3acef2-4007-46e7-b956-740f8f911233" />
<img width="791" height="374" alt="image" src="https://github.com/user-attachments/assets/c6a58dac-8fac-4211-831c-f42345245fe1" />
<img width="836" height="401" alt="image" src="https://github.com/user-attachments/assets/7a57e14a-4b44-4c33-8ffa-5e480703b7ce" />
<img width="773" height="390" alt="image" src="https://github.com/user-attachments/assets/73b2755c-d4b8-49f6-9806-24bfaf4ff8a2" />
<img width="846" height="410" alt="image" src="https://github.com/user-attachments/assets/d43a4836-e456-4026-a9a1-f4c086b9403e" />
<img width="846" height="355" alt="image" src="https://github.com/user-attachments/assets/e8565089-224b-4311-8512-80f5f35d7399" />





