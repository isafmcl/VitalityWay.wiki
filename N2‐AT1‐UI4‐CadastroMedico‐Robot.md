# Implementação — Teste de Interface 4: Cadastro de Médico

## Script Robot Framework

Arquivo: `tests/robot/cadastro_medico.robot`

    *** Settings ***
    Library    SeleniumLibrary

    Suite Setup       Fazer login e acessar tela de médicos
    Suite Teardown    Fechar navegador

    *** Test Cases ***

    CT01 - Deve cadastrar médico com dados válidos
        Dado que o usuário informa o nome    Dr. Guilherme Teste
        E informa o CRM    987654
        E seleciona a especialidade    e1
        Quando clicar em Cadastrar
        Então o sistema deve apresentar a mensagem    Médico cadastrado com sucesso

## Como executar

    python -m robot --outputdir tests/robot/results/cadastro_medico tests/robot/cadastro_medico.robot

O relatório será gerado em:

    tests/robot/results/cadastro_medico/report.html