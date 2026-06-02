# UI5 — Cadastro de Médico sem Autenticação — Relatório

## Objetivo

Validar se o sistema impede o cadastro de médicos sem autenticação válida.

## Resultado Esperado

O sistema deve bloquear a operação e retornar mensagem de erro de autorização.

## Resultado Obtido

O Robot Framework executou uma requisição para o endpoint de cadastro de médicos sem informar token de autenticação.

A API retornou o status HTTP 401 Unauthorized juntamente com a mensagem "Token inválido ou ausente".

O teste foi finalizado com status PASS.

## Evidências

* output_medico.xml
* log_medico.html
* report_medico.html

## Conclusão

Teste aprovado. O sistema bloqueou corretamente a tentativa de cadastro sem autenticação válida.
![alt](url)
<img width="1178" height="863" alt="image" src="https://github.com/user-attachments/assets/958e8db5-c497-4194-970b-460baaf71484" />
