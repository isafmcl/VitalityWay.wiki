# Relatório de Execução — Teste de API 1: Login

## Endpoint testado
`POST /login`

## Ambiente de Testes
| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:5000 |
| Data de execução | 29/05/2026 |

## Casos de Teste e Evidências

### CT01 — Login com credenciais válidas
- **Resultado esperado:** 200 — Login realizado com sucesso
- **Resultado obtido:** 200 — Login realizado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "3cfc655a-f5d7-4c3f-8d3a-e24efe84baad",
    "usuario": {
      "id": "u1",
      "nome": "Ana Cuidadora",
      "perfil": "cuidador"
    }
  }
}
```

---

### CT02 — E-mail vazio
- **Resultado esperado:** 400 — E-mail obrigatório
- **Resultado obtido:** 400 — E-mail obrigatório
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "E-mail obrigatório",
  "codigoErro": "EMAIL_OBRIGATORIO",
  "timestamp": "2026-05-29T19:14:34Z"
}
```

---

### CT03 — E-mail inválido
- **Resultado esperado:** 400 — E-mail inválido
- **Resultado obtido:** 400 — E-mail inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-29T19:14:34Z"
}
```

---

### CT04 — Senha vazia
- **Resultado esperado:** 400 — Senha obrigatória
- **Resultado obtido:** 400 — Senha obrigatória
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Senha obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA",
  "timestamp": "2026-05-29T19:15:23Z"
}
```

---

### CT05 — Credenciais inválidas
- **Resultado esperado:** 401 — Credenciais inválidas
- **Resultado obtido:** 401 — Credenciais inválidas
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-29T19:15:42Z"
}
```

---

## Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão
Os cinco casos de teste executados no endpoint `POST /login` apresentaram conformidade com o comportamento esperado, validando corretamente as partições de equivalência definidas na modelagem. Todos os testes passaram sem divergências entre resultado esperado e resultado obtido.

<img width="677" height="353" alt="image" src="https://github.com/user-attachments/assets/526b222d-4189-4e6f-8592-0d9fc9540c5b" />
<img width="805" height="477" alt="image" src="https://github.com/user-attachments/assets/88aa8f72-7bfe-4d1b-92cd-a2b094d10c27" />

----------------------------------------------------------------------------------------------------------------------------------

<img width="1181" height="392" alt="image" src="https://github.com/user-attachments/assets/a8961f35-12c8-4a1c-bd7f-4f526855a071" />
<img width="644" height="366" alt="image" src="https://github.com/user-attachments/assets/2138fc0b-8acc-4365-9b60-bc41d5b79ddf" />

----------------------------------------------------------------------------------------------------------------------------------

<img width="726" height="378" alt="image" src="https://github.com/user-attachments/assets/13975f6c-a272-4a1b-818e-e2eac4f41bc7" />
<img width="700" height="387" alt="image" src="https://github.com/user-attachments/assets/dca342e7-1045-47f0-bb27-f135b063c455" />

----------------------------------------------------------------------------------------------------------------------------------

<img width="1178" height="387" alt="image" src="https://github.com/user-attachments/assets/c0a316e4-7e3b-4f68-820b-1c880a15e7ba" />
<img width="599" height="357" alt="image" src="https://github.com/user-attachments/assets/9a4d6a9f-7f0d-4248-8306-882a848f2e1e" />

----------------------------------------------------------------------------------------------------------------------------------

<img width="800" height="392" alt="image" src="https://github.com/user-attachments/assets/203c1978-4b93-48c3-9d17-2b46c6339592" />
<img width="699" height="372" alt="image" src="https://github.com/user-attachments/assets/85bcfa19-f022-4748-86cf-711541377a89" />




