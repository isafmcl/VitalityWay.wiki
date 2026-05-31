<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CT13 — Robot Login credenciais válidas</h1><h2>Objetivo</h2><p>Verificar se o usuário consegue realizar login com credenciais válidas através da interface do sistema VitalityWay.</p><h2>Técnica de Teste</h2><p>Particionamento de Equivalência.</p><h3>Partições</h3>
Partição | Descrição | Resultado Esperado
-- | -- | --
P1 | E-mail vazio | E-mail obrigatório
P2 | Senha vazia | Senha obrigatória
P3 | Credenciais válidas | Login realizado com sucesso
P4 | Credenciais inválidas | Credenciais inválidas

<h2>Implementação</h2><p>Ferramenta utilizada:</p><ul><li><p>Robot Framework</p></li><li><p>SeleniumLibrary</p></li><li><p>Google Chrome</p></li></ul><p>Arquivo de teste:</p><pre><code class="language-text">tests/robot/login_test.robot
</code></pre><p>URL testada:</p><pre><code class="language-text">http://localhost:5500
</code></pre><h2>Casos de Teste Executados</h2><h3>CT01 - Deve realizar login com credenciais válidas</h3><p>Dados:</p><ul><li><p>E-mail: <a href="mailto:cuidador@email.com">cuidador@email.com</a></p></li><li><p>Senha: 12345678</p></li></ul><p>Resultado esperado:</p><p>Login realizado com sucesso e exibição da página inicial.</p><h3>CT02 - Deve exibir erro ao deixar e-mail vazio</h3><p>Resultado esperado:</p><p>Mensagem "E-mail obrigatório".</p><h3>CT03 - Deve exibir erro ao deixar senha vazia</h3><p>Resultado esperado:</p><p>Mensagem "Senha obrigatória".</p><h3>CT04 - Deve exibir erro com credenciais inválidas</h3><p>Resultado esperado:</p><p>Mensagem "Credenciais inválidas".</p><h2>Resultado da Execução</h2><p>Execução realizada com sucesso.</p><p>Resultado obtido:</p><pre><code class="language-text">4 tests, 4 passed, 0 failed
</code></pre><h2>Evidência</h2><p>Inserir print da execução do Robot Framework contendo:</p><pre><code class="language-text">Login Test
4 tests, 4 passed, 0 failed
</code></pre><h2>Conclusão</h2><p>Todos os cenários previstos foram executados com sucesso, demonstrando que a funcionalidade de autenticação do sistema está funcionando conforme esperado.</p></body></html><!--EndFragment-->
</body>
</html># CT13 — Robot Login credenciais válidas

## Objetivo

Verificar se o usuário consegue realizar login com credenciais válidas através da interface do sistema VitalityWay.

## Técnica de Teste

Particionamento de Equivalência.

### Partições

| Partição | Descrição             | Resultado Esperado          |
| -------- | --------------------- | --------------------------- |
| P1       | E-mail vazio          | E-mail obrigatório          |
| P2       | Senha vazia           | Senha obrigatória           |
| P3       | Credenciais válidas   | Login realizado com sucesso |
| P4       | Credenciais inválidas | Credenciais inválidas       |

## Implementação

Ferramenta utilizada:

* Robot Framework
* SeleniumLibrary
* Google Chrome

Arquivo de teste:

```text
tests/robot/login_test.robot
```

URL testada:

```text
http://localhost:5500
```

## Casos de Teste Executados

### CT01 - Deve realizar login com credenciais válidas

Dados:

* E-mail: [[cuidador@email.com](mailto:cuidador@email.com)](mailto:cuidador@email.com)
* Senha: 12345678

Resultado esperado:

Login realizado com sucesso e exibição da página inicial.

### CT02 - Deve exibir erro ao deixar e-mail vazio

Resultado esperado:

Mensagem "E-mail obrigatório".

### CT03 - Deve exibir erro ao deixar senha vazia

Resultado esperado:

Mensagem "Senha obrigatória".

### CT04 - Deve exibir erro com credenciais inválidas

Resultado esperado:

Mensagem "Credenciais inválidas".

## Resultado da Execução

Execução realizada com sucesso.

Resultado obtido:

```text
4 tests, 4 passed, 0 failed
```

## Evidência

Inserir print da execução do Robot Framework contendo:

```text
Login Test
4 tests, 4 passed, 0 failed
```

## Conclusão

Todos os cenários previstos foram executados com sucesso, demonstrando que a funcionalidade de autenticação do sistema está funcionando conforme esperado.


<img width="1131" height="440" alt="image" src="https://github.com/user-attachments/assets/88196bf8-35a0-46be-a58c-0e3b411b3bfe" />
![alt](url)
<img width="1131" height="440" alt="image" src="https://github.com/user-attachments/assets/a95ca8b9-3074-4f4f-820b-491d9734c5cb" />
