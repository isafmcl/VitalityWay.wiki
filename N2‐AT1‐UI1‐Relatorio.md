# Relatório de Execução — Teste de Interface 1: Login

## Tela testada
Login — `http://localhost:3000`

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
python -m robot --outputdir tests/robot/results/login tests/robot/login_test.robot
```

## Resultado dos Testes

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Login válido | Página inicial exibida | Página inicial exibida | ✅ Aprovado |
| CT02 — E-mail vazio | "E-mail obrigatório" | "E-mail obrigatório" | ✅ Aprovado |
| CT03 — Senha vazia | "Senha obrigatória" | "Senha obrigatória" | ✅ Aprovado |
| CT04 — Credenciais inválidas | "Credenciais inválidas" | "Credenciais inválidas" | ✅ Aprovado |

## Evidência do Report.html

O teste foi executado com sucesso. O relatório gerado pelo Robot Framework mostra:

- **Status:** All tests passed ✅ (em verde)
- **Total de testes:** 4
- **Aprovados:** 4
- **Falhados:** 0
- **Tempo total:** 00:00:07.307

### Detalhe dos testes

**Login Test**
- CT01 — Deve realizar login com credenciais válidas: PASS
- CT02 — Deve exibir erro ao deixar e-mail vazio: PASS
- CT03 — Deve exibir erro ao deixar senha vazia: PASS
- CT04 — Deve exibir erro com credenciais inválidas: PASS

### Arquivos gerados

| Arquivo | Localização |
|---------|------------|
| report.html | tests/robot/results/login/report.html |
| log.html | tests/robot/results/login/log.html |
| output.xml | tests/robot/results/login/output.xml |

## Resumo

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão
Os quatro casos de teste automatizados com Robot Framework apresentaram conformidade com o comportamento esperado da tela de login, validando corretamente as partições de equivalência definidas na modelagem. Todos os testes passaram sem divergências entre resultado esperado e resultado obtido.

<img width="1897" height="855" alt="image" src="https://github.com/user-attachments/assets/7003aea4-f03d-4a17-a410-24a77be621d7" />
