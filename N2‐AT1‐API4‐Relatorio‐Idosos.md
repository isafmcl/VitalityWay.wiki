# Relatório de Execução — Teste de API 4: Idosos

## Endpoint testado

`GET /idosos`

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://127.0.0.1:5000 |
| Data de execução | 30/05/2026 |

## Casos de Teste e Evidências

### CT01 — Listagem de idosos

- Resultado esperado: 200 — Idosos listados com sucesso
- Resultado obtido: 200 — Idosos listados com sucesso
- Status: ✅ Aprovado

#### Evidência (Response Body)

```json
{
  "dados": [
    {
      "dataNascimento": "1945-03-12",
      "id": "i1",
      "nome": "Maria Aparecida"
    },
    {
      "dataNascimento": "1938-07-20",
      "id": "i2",
      "nome": "José Ferreira"
    }
  ],
  "mensagem": "Idosos listados com sucesso",
  "status": "sucesso"
}
```

---

## Resumo

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 1 | 1 | 0 |

## Conclusão

O caso de teste executado no endpoint `GET /idosos` apresentou conformidade com o comportamento esperado, retornando corretamente a lista de idosos cadastrados. O resultado obtido correspondeu ao resultado esperado definido na modelagem.

## Evidências

<img width="1920" height="930" alt="Teste 2 - Idosos" src="https://github.com/user-attachments/assets/0b9861c1-bd77-4403-bc96-85f892585748" />
