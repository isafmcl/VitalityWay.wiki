<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI6 — Logoff com Sucesso — Modelagem</h1><h2>Caso de Teste</h2><p>Logoff com sucesso.</p><h2>Objetivo</h2><p>Validar se o sistema encerra corretamente a sessão do usuário quando a funcionalidade de logoff é acionada.</p><h2>Pré-condições</h2><ul><li><p>Backend do sistema em execução.</p></li><li><p>Frontend disponível em ambiente local.</p></li><li><p>Robot Framework instalado.</p></li><li><p>SeleniumLibrary instalada.</p></li><li><p>Usuário válido cadastrado no sistema.</p></li></ul><h2>Massa de Teste</h2>
Campo | Valor
-- | --
E-mail | admin@email.com
Senha | admin123

<h2>Passos Executados</h2><ol><li><p>Abrir o navegador Chrome.</p></li><li><p>Acessar a aplicação VitalityWay.</p></li><li><p>Realizar login com credenciais válidas.</p></li><li><p>Aguardar o carregamento da página inicial.</p></li><li><p>Clicar no botão "Sair".</p></li><li><p>Verificar se o sistema retorna para a tela de login.</p></li></ol><h2>Resultado Esperado</h2><p>O sistema deve encerrar a sessão do usuário e retornar para a tela de autenticação.</p></body></html><!--EndFragment-->
</body>
</html># UI6 — Logoff com Sucesso — Modelagem

## Caso de Teste

Logoff com sucesso.

## Objetivo

Validar se o sistema encerra corretamente a sessão do usuário quando a funcionalidade de logoff é acionada.

## Pré-condições

* Backend do sistema em execução.
* Frontend disponível em ambiente local.
* Robot Framework instalado.
* SeleniumLibrary instalada.
* Usuário válido cadastrado no sistema.

## Massa de Teste

| Campo  | Valor                                     |
| ------ | ----------------------------------------- |
| E-mail | [[admin@email.com](mailto:admin@email.com)](mailto:admin@email.com) |
| Senha  | admin123                                  |

## Passos Executados

1. Abrir o navegador Chrome.
2. Acessar a aplicação VitalityWay.
3. Realizar login com credenciais válidas.
4. Aguardar o carregamento da página inicial.
5. Clicar no botão "Sair".
6. Verificar se o sistema retorna para a tela de login.

## Resultado Esperado

O sistema deve encerrar a sessão do usuário e retornar para a tela de autenticação.