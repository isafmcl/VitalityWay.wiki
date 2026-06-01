# Implementação — Teste de Interface 3: Cadastro de Usuário

## Script Robot Framework

Arquivo: `tests/robot/cadastro_usuario.robot`

    *** Settings ***
    Library    SeleniumLibrary

    Suite Setup       Abrir navegador na tela de cadastro
    Suite Teardown    Fechar navegador
    Test Setup        Garantir tela de cadastro

    *** Variables ***
    ${URL}             http://localhost:3000
    ${BROWSER}         chrome
    ${LINK_CADASTRO}   id=link-signup
    ${INPUT_NOME}      id=signup-nome
    ${INPUT_EMAIL}     id=signup-email
    ${INPUT_SENHA}     id=signup-senha
    ${BTN_CADASTRAR}   css=#form-signup button[type=submit]
    ${MSG_LOGIN}       id=msg-login
    ${MSG_SIGNUP}      id=msg-signup

    *** Test Cases ***

    CT01 - Deve cadastrar usuário com dados válidos
        Dado que o usuário informa o nome    Guilherme Teste Robot
        E informa o email    guilherme.robot999@email.com
        E informa a senha    123456
        Quando clicar em Cadastrar
        Então o sistema deve exibir mensagem de cadastro realizado

    CT02 - Deve exibir erro com nome inválido
        Dado que o usuário informa o nome    Gu
        E informa o email    guilherme.nomeinvalido@email.com
        E informa a senha    123456
        Quando clicar em Cadastrar
        Então o sistema deve apresentar mensagem na tela de cadastro    Nome deve ter pelo menos 3 caracteres

    CT03 - Deve exibir erro com email inválido
        Dado que o usuário informa o nome    Guilherme Teste
        E informa o email    emailinvalido
        E informa a senha    123456
        Quando clicar em Cadastrar
        Então o sistema deve apresentar mensagem na tela de cadastro    E-mail inválido

    CT04 - Deve exibir erro com senha inválida
        Dado que o usuário informa o nome    Guilherme Teste
        E informa o email    guilherme.senhainvalida@email.com
        E informa a senha    123
        Quando clicar em Cadastrar
        Então o sistema deve apresentar mensagem na tela de cadastro    Senha deve ter pelo menos 6 caracteres

## Como executar

    python -m robot --outputdir tests/robot/results/cadastro_usuario tests/robot/cadastro_usuario.robot

O relatório será gerado em: `tests/robot/results/cadastro_usuario/report.html`