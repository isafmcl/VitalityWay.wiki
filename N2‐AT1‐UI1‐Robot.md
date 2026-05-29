# Implementação — Teste de Interface 1: Login

## Script Robot Framework

**Arquivo:** `tests/robot/login_test.robot`

```robotframework
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir navegador na tela de login
Suite Teardown    Fechar navegador

*** Variables ***
${URL}            http://localhost:3000
${BROWSER}        chrome
${INPUT_EMAIL}    id=login-email
${INPUT_SENHA}    id=login-senha
${BTN_ENTRAR}     css=#form-login button[type=submit]
${MSG}            id=msg-login
${TITULO_HOME}    id=home-boas-vindas

*** Test Cases ***

CT01 - Deve realizar login com credenciais válidas
    [Documentation]    Partição P3 — credenciais válidas → login realizado com sucesso
    Dado que o usuário informa o e-mail    cuidador@email.com
    E informa a senha    12345678
    Quando clicar em Entrar
    Então o sistema deve exibir a página inicial

CT02 - Deve exibir erro ao deixar e-mail vazio
    [Documentation]    Partição P1 — e-mail vazio → mensagem "E-mail obrigatório"
    Dado que o usuário informa o e-mail    ${EMPTY}
    E informa a senha    12345678
    Quando clicar em Entrar
    Então o sistema deve apresentar a mensagem    E-mail obrigatório

CT03 - Deve exibir erro ao deixar senha vazia
    [Documentation]    Partição P1 — senha vazia → mensagem "Senha obrigatória"
    Dado que o usuário informa o e-mail    cuidador@email.com
    E informa a senha    ${EMPTY}
    Quando clicar em Entrar
    Então o sistema deve apresentar a mensagem    Senha obrigatória

CT04 - Deve exibir erro com credenciais inválidas
    [Documentation]    Partição P2 — senha errada → mensagem "Credenciais inválidas"
    Dado que o usuário informa o e-mail    cuidador@email.com
    E informa a senha    senhaerrada
    Quando clicar em Entrar
    Então o sistema deve apresentar a mensagem    Credenciais inválidas

*** Keywords ***

Abrir navegador na tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=10s

Dado que o usuário informa o e-mail
    [Arguments]    ${email}=${EMPTY}
    Clear Element Text    ${INPUT_EMAIL}
    Run Keyword If    '${email}' != '${EMPTY}'    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Clear Element Text    ${INPUT_SENHA}
    Run Keyword If    '${senha}' != '${EMPTY}'    Input Password    ${INPUT_SENHA}    ${senha}

Quando clicar em Entrar
    Click Button    ${BTN_ENTRAR}
    Sleep    0.5s

Então o sistema deve exibir a página inicial
    Wait Until Element Is Visible    ${TITULO_HOME}    timeout=5s
    Element Text Should Contain    ${TITULO_HOME}    Olá
    Execute JavaScript    document.querySelector('#btn-logout').click()
    Sleep    0.5s

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Wait Until Element Is Visible    ${MSG}    timeout=5s
    Element Text Should Be    ${MSG}    ${mensagem_esperada}

Fechar navegador
    Close Browser
```

## Como executar

```bash
python -m robot --outputdir tests/robot/results/login tests/robot/login_test.robot
```

O relatório foi gerado em: `tests/robot/results/login/report.html`