# Modelagem — Teste de Interface 4: Cadastro de Médico

**Tela testada:** Tela de Cadastro de Médico (http://localhost:3000 → menu Médicos)

**Técnica:** Particionamento de Equivalência

## Interface

A tela de cadastro de médico possui os campos Nome, CRM e Especialidade. O sistema valida os dados informados antes de realizar o cadastro.

## Partições de Equivalência — campo `crm`

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | CRM válido | CRM contendo 6 dígitos numéricos | Médico cadastrado com sucesso |

## Casos de Teste Derivados

| Caso | CRM | Resultado Esperado |
|---------|---------|---------|
| CT01 | 987654 | Médico cadastrado com sucesso |

> Para o caso de teste executado, os demais campos (Nome e Especialidade) são preenchidos corretamente para isolar o campo CRM como único fator de teste.[text](url)