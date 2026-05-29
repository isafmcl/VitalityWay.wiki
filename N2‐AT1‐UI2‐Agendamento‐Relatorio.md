# Relatório de Execução — Teste de Interface 2: Agendamento de Consulta

## Tela testada
Agendamento de Consulta — `http://localhost:3000` (menu Consultas)

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework + SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 29/05/2026 |

## Comando de execução

```bash
python -m robot --outputdir tests/robot/results/agendamento tests/robot/agendamento_test.robot
```

## Resultado dos Testes

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Data vazia | "Data obrigatória" | "Data obrigatória" | ✅ Aprovado |
| CT02 — Data passada | "Data inválida" | "Data inválida" | ✅ Aprovado |
| CT03 — Data futura válida | "Consulta agendada com sucesso" | "Consulta agendada com sucesso" | ✅ Aprovado |

## Evidência do Report.html

O teste foi executado com sucesso. O relatório gerado pelo Robot Framework mostra:

- **Status:** All tests passed ✅ (em verde)
- **Total de testes:** 3
- **Aprovados:** 3
- **Falhados:** 0
- **Tempo total:** 00:00:19.432

### Detalhe dos testes

**Agendamento Test**
- CT01 — Deve validar data obrigatória: PASS
- CT02 — Deve validar data passada: PASS
- CT03 — Deve agendar consulta com data futura válida: PASS

### Arquivos gerados

| Arquivo | Localização |
|---------|------------|
| report.html | tests/robot/results/agendamento/report.html |
| log.html | tests/robot/results/agendamento/log.html |
| output.xml | tests/robot/results/agendamento/output.xml |

## Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão
Os três casos de teste automatizados confirmaram que a tela de agendamento valida corretamente o campo de data, aceitando apenas datas futuras e rejeitando campos vazios ou datas passadas, conforme as partições de equivalência definidas na modelagem. Todos os testes passaram sem divergências entre resultado esperado e resultado obtido.

<img width="1894" height="755" alt="image" src="https://github.com/user-attachments/assets/cbfdd6bd-ba19-42bc-9de2-9dcd3ec5df66" />


