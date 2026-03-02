Requisitos Funcionais 

| ID | Descrição do Requisito (Sistema) | Prioridade | Classificação | Referência |
|:---|:---|:---|:---|:---|
|RF1| O sistema deve disparar alarmes visuais e sonoros nos dispositivos móveis dos cuidadores nos horários agendados. | Alta | Funcional | RdN01 / HdU01 |
|RF2| O sistema deve permitir o registro de sinais vitais (Pressão, Glicemia, Temperatura). | Alta | Funcional | RdN02 |
|RF3| O sistema deve gerar um relatório semanal em PDF consolidando todos os eventos da rotina. | Média | Funcional | HdU03 |
|RF4| O sistema deve garantir que o tempo de resposta do botão de emergência seja inferior a 2 segundos. | Alta | Não Funcional | HdU03 |

---

Critérios de Aceitação 

Cenário: Registro de Medicação (RF1)
Dado que** o idoso tem um medicamento agendado para as 14:00;  
Quando** o cuidador clicar no botão "Confirmar Ingestão";  
Então** o sistema deve registrar a data e hora exata da ação;  
E remover o alerta da tela principal.

Cenário: Alerta de Saúde Crítico (RF2)
Dado que o cuidador está inserindo a temperatura do idoso;  
Quando o valor inserido for maior ou igual a 38.5°C;  
Então o sistema deve exibir um aviso em destaque: "ALERTA DE FEBRE";  
E enviar uma notificação push para os familiares cadastrados.