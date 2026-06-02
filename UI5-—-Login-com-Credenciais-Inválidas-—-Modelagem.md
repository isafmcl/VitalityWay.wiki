<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI5 — Login com Credenciais Inválidas — Modelagem</h1><h2>Caso de Teste</h2><p>Login com credenciais inválidas.</p><h2>Objetivo</h2><p>Validar se o sistema impede o acesso quando o usuário informa uma senha incorreta.</p><h2>Pré-condições</h2><ul><li><p>Backend em execução.</p></li><li><p>Frontend disponível.</p></li><li><p>Robot Framework instalado.</p></li><li><p>SeleniumLibrary instalada.</p></li></ul><h2>Massa de Teste</h2>
Campo | Valor
-- | --
E-mail | admin@email.com
Senha | senhaerrada

<h2>Passos Executados</h2><ol><li><p>Abrir o navegador Chrome.</p></li><li><p>Acessar a aplicação VitalityWay.</p></li><li><p>Informar e-mail válido.</p></li><li><p>Informar senha incorreta.</p></li><li><p>Clicar no botão Entrar.</p></li><li><p>Verificar a mensagem exibida pelo sistema.</p></li></ol><h2>Resultado Esperado</h2><p>O sistema deve impedir o login e exibir a mensagem "Credenciais inválidas".</p></body></html><!--EndFragment-->
</body>
</html># UI5 — Login com Credenciais Inválidas — Modelagem

## Caso de Teste

Login com credenciais inválidas.

## Objetivo

Validar se o sistema impede o acesso quando o usuário informa uma senha incorreta.

## Pré-condições

* Backend em execução.
* Frontend disponível.
* Robot Framework instalado.
* SeleniumLibrary instalada.

## Massa de Teste

| Campo  | Valor                                     |
| ------ | ----------------------------------------- |
| E-mail | [[admin@email.com](mailto:admin@email.com)](mailto:admin@email.com) |
| Senha  | senhaerrada                               |

## Passos Executados

1. Abrir o navegador Chrome.
2. Acessar a aplicação VitalityWay.
3. Informar e-mail válido.
4. Informar senha incorreta.
5. Clicar no botão Entrar.
6. Verificar a mensagem exibida pelo sistema.

## Resultado Esperado

O sistema deve impedir o login e exibir a mensagem "Credenciais inválidas".