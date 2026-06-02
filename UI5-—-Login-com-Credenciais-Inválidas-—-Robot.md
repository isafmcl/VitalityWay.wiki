# UI5 — Login com Credenciais Inválidas — Robot

## Script Utilizado

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}      http://localhost:3000
${EMAIL}    admin@email.com
${SENHA}    senhaerrada

*** Test Cases ***
Login Com Credenciais Invalidas
    Open Browser    ${URL}    chrome
    Maximize Browser Window

    Input Text    id=login-email    ${EMAIL}
    Input Text    id=login-senha    ${SENHA}

    Click Button    Entrar

    Sleep    3s

    Page Should Contain    Credenciais inválidas

    Capture Page Screenshot

    Close Browser
```

## Ferramentas Utilizadas

* Robot Framework
* SeleniumLibrary
* Google Chrome

## Resultado

Teste executado com sucesso.
Resultado final: PASS.
