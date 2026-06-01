# Relatório de Execução — Teste de API 3: Especialidades

## Endpoint testado

`GET /especialidades`

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://127.0.0.1:5000 |
| Data de execução | 30/05/2026 |

## Casos de Teste e Evidências

### CT01 — Listagem de especialidades

- Resultado esperado: 200 — Especialidades listadas com sucesso
- Resultado obtido: 200 — Especialidades listadas com sucesso
- Status: ✅ Aprovado

#### Evidência (Response Body)

```json
{
  "dados": [
    {
      "id": "e1",
      "nome": "Cardiologia"
    },
    {
      "id": "e2",
      "nome": "Geriatria"
    },
    {
      "id": "e3",
      "nome": "Neurologia"
    }
  ],
  "mensagem": "Especialidades listadas com sucesso",
  "status": "sucesso"
}
```

---

## Resumo

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 1 | 1 | 0 |

## Conclusão

O caso de teste executado no endpoint `GET /especialidades` apresentou conformidade com o comportamento esperado, retornando corretamente a lista de especialidades cadastradas. O resultado obtido correspondeu ao resultado esperado definido na modelagem.

## Evidências

<img width="1920" height="929" alt="Teste 1 - Especialidades" src="https://github.com/user-attachments/assets/b36db47c-ed93-4012-b225-fe96761aac84" />
