<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CT14 — Robot Agendamento consulta válida</h1><h2>Objetivo</h2><p>Verificar se o usuário consegue agendar uma consulta médica através da interface do sistema VitalityWay.</p><h2>Técnica de Teste</h2><p>Particionamento de Equivalência.</p><h3>Partições</h3>
Partição | Descrição | Resultado Esperado
-- | -- | --
P1 | Data não preenchida | Data obrigatória
P2 | Data no passado | Data inválida
P3 | Data futura válida | Consulta agendada com sucesso

<h2>Implementação</h2><p>Ferramenta utilizada:</p><ul><li><p>Robot Framework</p></li><li><p>SeleniumLibrary</p></li><li><p>Google Chrome</p></li></ul><p>Arquivo de teste:</p><pre><code class="language-text">tests/robot/agendamento_test.robot
</code></pre><p>URL testada:</p><pre><code class="language-text">http://localhost:5500
</code></pre><h2>Casos de Teste Executados</h2><h3>CT01 - Deve exibir erro quando data não é preenchida</h3><p>Dados:</p><ul><li><p>Idoso: Maria Aparecida</p></li><li><p>Médico: Dra. Ana Lima</p></li><li><p>Data: vazia</p></li><li><p>Hora: 10:00</p></li><li><p>Local: UBS Centro</p></li></ul><p>Resultado esperado:</p><p>Mensagem:</p><pre><code class="language-text">Data obrigatória
</code></pre><h3>CT02 - Deve exibir erro quando data é passada</h3><p>Dados:</p><ul><li><p>Idoso: Maria Aparecida</p></li><li><p>Médico: Dra. Ana Lima</p></li><li><p>Data: 2020-01-01</p></li><li><p>Hora: 10:00</p></li><li><p>Local: UBS Centro</p></li></ul><p>Resultado esperado:</p><p>Mensagem:</p><pre><code class="language-text">Data inválida
</code></pre><h3>CT03 - Deve agendar consulta com data futura válida</h3><p>Dados:</p><ul><li><p>Idoso: Maria Aparecida</p></li><li><p>Médico: Dra. Ana Lima</p></li><li><p>Data: 2026-07-10</p></li><li><p>Hora: 14:30</p></li><li><p>Local: UBS Centro</p></li></ul><p>Resultado esperado:</p><p>Mensagem:</p><pre><code class="language-text">Consulta agendada com sucesso
</code></pre><p>e exibição da consulta na lista.</p><h2>Resultado da Execução</h2><p>Execução realizada com sucesso.</p><p>Resultado obtido:</p><pre><code class="language-text">3 tests, 3 passed, 0 failed
</code></pre><h2>Evidência</h2><p>Inserir:</p><ul><li><p>Print da execução do Robot Framework mostrando:</p></li></ul><pre><code class="language-text">Agendamento Test
3 tests, 3 passed, 0 failed
</code></pre><ul><li><p>Print da tela do sistema exibindo a consulta agendada na tabela "Consultas Agendadas".</p></li></ul><h2>Conclusão</h2><p>Todos os cenários previstos foram executados com sucesso. O sistema validou corretamente datas inválidas e permitiu o cadastro de consultas com dados válidos, apresentando o comportamento esperado.</p></body></html><!--EndFragment-->
</body>
</html>![alt](url)
<img width="1131" height="359" alt="image" src="https://github.com/user-attachments/assets/173a29e8-2a70-429e-9b0c-2b051d477693" />
