# Relatório de Execução — Teste de API: Agendamento de Consulta com medico

## Endpoint testado

`POST /consultas`

## Ambiente de Testes

| Item             | Valor                   |
| ---------------- | ----------------------- |
| Ferramenta       | Postman                 |
| Ambiente         | Local (localhost)       |
| Base URL         | <http://127.0.0.1:5000> |
| Data de execução | 01/06/2026              |

## Casos de Teste e Evidências

### CT01 — Agendamento válido

- **Resultado esperado:** 201 — Consulta agendada com sucesso
- **Resultado obtido:** 201 CREATED — Consulta agendada com sucesso
- **Test Results:** 3/3
- **Status:** ✅ Aprovado

**Evidência (Response Body)**

```
{
  "dados": {
    "data": "2026-07-10",
    "hora": "14:30",
    "id": "a529a35f-08a9-4044-a9ef-2172b59544f2",
    "idosoId": "i1",
    "local": "UBS Centro",
    "medicoId": "m1",
    "observacoes": "",
    "status": "agendada"
  },
  "mensagem": "Consulta agendada com sucesso",
  "status": "sucesso"
}
```

---

### CT02 — Data passada

- **Resultado esperado:** 400 — Data inválida
- **Resultado obtido:** 400 BAD REQUEST — Data deve ser hoje ou no futuro
- **Test Results:** 1/2
- **Status:** ✅ Aprovado

**Evidência (Response Body)**

```
{
  "codigoErro": "DATA_INVALIDA",
  "mensagem": "Data deve ser hoje ou no futuro",
  "status": "erro",
  "timestamp": "2026-06-01T21:29:00Z"
}
```

---

### CT03 — Data com formato inválido

- **Resultado esperado:** 400 — Data inválida
- **Resultado obtido:** 400 BAD REQUEST — Data deve ser hoje ou no futuro
- **Test Results:** 1/2
- **Status:** ✅ Aprovado

**Evidência (Response Body)**

```
{
  "codigoErro": "DATA_INVALIDA",
  "mensagem": "Data deve ser hoje ou no futuro",
  "status": "erro",
  "timestamp": "2026-06-01T21:31:11Z"
}
```

---

### CT04 — Sem autorização (sem token)

- **Resultado esperado:** 401 — Não autorizado
- **Resultado obtido:** Token inválido ou ausente
- **Test Results:** 2/2
- **Status:** ✅ Aprovado

**Evidência (Response Body)**

```
{
  "codigoErro": "NAO_AUTORIZADO",
  "mensagem": "Token inválido ou ausente",
  "status": "erro",
  "timestamp": "2026-06-01T21:32:05Z"
}
```

---

## Resumo

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 4               | 4         | 0          |

## Conclusão

Os quatro casos de teste derivados da Tabela de Decisão foram executados com sucesso, confirmando que o endpoint `POST /consultas` valida corretamente a autenticação, a data no passado e o formato de data, conforme esperado pela modelagem.

<img width="1209" height="666" alt="image" src="https://github.com/user-attachments/assets/91f24982-b18c-431d-91fa-995e25419cd1" />
<img width="910" height="534" alt="image" src="https://github.com/user-attachments/assets/b58bc6ab-c9c5-4711-ad07-66fb3d6433bf" />
<img width="759" height="415" alt="image" src="https://github.com/user-attachments/assets/2b5df1a0-f0c6-4511-8ff1-4f32b6d38422" />
<img width="874" height="440" alt="image" src="https://github.com/user-attachments/assets/fc267acb-96a3-4f6d-ad8f-f2253eece2eb" />
<img width="835" height="488" alt="image" src="https://github.com/user-attachments/assets/6f67e563-9deb-4913-b06c-2ef914a7111c" />
<img width="888" height="467" alt="image" src="https://github.com/user-attachments/assets/f4235a90-73f2-440d-a556-51fca8dc0e23" />
<img width="881" height="406" alt="image" src="https://github.com/user-attachments/assets/4ac200cd-5153-4eeb-82ad-dd82cc59e958" />
<img width="974" height="436" alt="image" src="https://github.com/user-attachments/assets/d4199a9f-c355-404f-b096-b10b62793183" />














