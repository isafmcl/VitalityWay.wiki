# Relatório de Execução — Teste de Interface 3: Cadastro de Usuário

## Tela testada

Cadastro de Usuário — http://localhost:3000

## Ambiente de Testes

| Item | Valor |
|---------|---------|
| Ferramenta | Robot Framework + SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 30/05/2026 |

## Comando de execução

    python -m robot --outputdir tests/robot/results/cadastro_usuario tests/robot/cadastro_usuario.robot

## Resultado dos Testes

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 — Cadastro válido | Cadastro realizado! Faça login para continuar. | Cadastro realizado! Faça login para continuar. | ✅ Aprovado |
| CT02 — Nome inválido | Nome deve ter pelo menos 3 caracteres | Nome deve ter pelo menos 3 caracteres | ✅ Aprovado |
| CT03 — E-mail inválido | E-mail inválido | E-mail inválido | ✅ Aprovado |
| CT04 — Senha inválida | Senha deve ter pelo menos 6 caracteres | Senha deve ter pelo menos 6 caracteres | ✅ Aprovado |

## Evidência do Report.html

O teste foi executado com sucesso. O relatório gerado pelo Robot Framework mostra:

- Status: All tests passed ✅
- Total de testes: 4
- Aprovados: 4
- Falhados: 0

## Detalhe dos testes

### Cadastro Usuário Test

- CT01 — Deve cadastrar usuário com dados válidos: PASS
- CT02 — Deve exibir erro com nome inválido: PASS
- CT03 — Deve exibir erro com e-mail inválido: PASS
- CT04 — Deve exibir erro com senha inválida: PASS

## Arquivos gerados

| Arquivo | Localização |
|---------|---------|
| report.html | tests/robot/results/cadastro_usuario/report.html |
| log.html | tests/robot/results/cadastro_usuario/log.html |
| output.xml | tests/robot/results/cadastro_usuario/output.xml |

## Resumo

| Total de testes | Aprovados | Reprovados |
|---------|---------|---------|
| 4 | 4 | 0 |

## Conclusão

Os quatro casos de teste automatizados com Robot Framework apresentaram conformidade com o comportamento esperado da tela de cadastro de usuário, validando corretamente os campos Nome, E-mail e Senha. Todos os testes passaram sem divergências entre o resultado esperado e o resultado obtido.

## Evidência

<img width="1904" height="747" alt="Cadastro usuário report" src="https://github.com/user-attachments/assets/55cd4e75-08cb-4582-830f-8818f88eff95" />