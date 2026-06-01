# Relatório de Execução — Teste de Interface 4: Cadastro de Médico

## Tela testada

Cadastro de Médico — http://localhost:3000

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Robot Framework + SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 30/05/2026 |

## Comando de execução

    python -m robot --outputdir tests/robot/results/cadastro_medico tests/robot/cadastro_medico.robot

## Resultado dos Testes

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 — Cadastro de médico válido | Médico cadastrado com sucesso | Médico cadastrado com sucesso | ✅ Aprovado |

## Evidência do Report.html

O teste foi executado com sucesso. O relatório gerado pelo Robot Framework mostra:

- Status: All tests passed ✅
- Total de testes: 1
- Aprovados: 1
- Falhados: 0

## Detalhe dos testes

### Cadastro Médico Test

- CT01 — Deve cadastrar médico com dados válidos: PASS

## Arquivos gerados

| Arquivo | Localização |
|---------|---------|
| report.html | tests/robot/results/cadastro_medico/report.html |
| log.html | tests/robot/results/cadastro_medico/log.html |
| output.xml | tests/robot/results/cadastro_medico/output.xml |

## Resumo

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 1 | 1 | 0 |

## Conclusão

O caso de teste automatizado com Robot Framework apresentou conformidade com o comportamento esperado da tela de cadastro de médico. O cadastro foi realizado com sucesso e o resultado obtido correspondeu ao resultado esperado definido na modelagem.

## Evidência

<img width="1905" height="648" alt="Cadastro medico report" src="https://github.com/user-attachments/assets/46f9b5a1-04d0-4985-860c-37ab629061be" />

