## Histórico de Revisões
| **Data**       | **Versão** | **Autor**         | **Descrição** |
|----------------|------------|-------------------|---------------|
|                |            |                   |               |

---

## Revisões do Documento
| **Data**       | **Versão** | **Nome da Revisão** | **Informações de Contato** |
|----------------|------------|---------------------|----------------------------|
|                |            |                     |                            |

---

## Aprovação do Documento
| **Data**       | **Versão** | **Nome**            | **Informações de Contato** |
|----------------|------------|---------------------|----------------------------|
|                |            |                     |                            |

---

# Casos de Uso do Sistema de Gestão

## Caso de Uso: E1 - Adicionar Aluno

**Descrição:** Registra dados do aluno no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário preenche os dados corretamente e o aluno é cadastrado com sucesso.                    |
| Cenário 2   | **Dados obrigatórios ausentes:** Secretário tenta confirmar o cadastro sem preencher todos os campos obrigatórios. |
| Cenário 3   | **Dados inválidos fornecidos:** Secretário insere dados inválidos e o sistema exibe mensagem de erro.              |
| Cenário 4   | **Taxa de filiação não paga:** Secretário tenta cadastrar aluno sem a confirmação do pagamento da taxa.            |

---

### Tabela de Decisão

| **Condição**                               | **C1: Todos os dados válidos e taxa paga** | **C2: Dados obrigatórios ausentes** | **C3: Dados inválidos fornecidos** | **C4: Taxa não paga**        |
|--------------------------------------------|--------------------------------------------|-------------------------------------|-------------------------------------|------------------------------|
| Secretário preenche todos os campos?       | Sim                                        | Não                                 | Sim                                 | Sim                          |
| Dados fornecidos são válidos?              | Sim                                        | -                                   | Não                                 | Sim                          |
| Taxa de filiação foi paga?                 | Sim                                        | Sim                                 | Sim                                 | Não                          |
| **Resultado Esperado**                     | Cadastro realizado com sucesso             | Erro: Campos obrigatórios ausentes  | Erro: Dados inválidos fornecidos    | Erro: Taxa não foi paga      |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Confirma que a taxa de filiação do aluno foi paga.
3. Seleciona a opção **“Cadastrar Aluno”**.
4. Sistema exibe a tela de cadastro de alunos.
5. Secretário preenche todos os campos obrigatórios com dados válidos:
   - Nome: "Ana Silva"
   - CPF: "123.456.789-10"
   - Data de nascimento: "10/02/2000"
   - Endereço: "Rua A, nº 100"
   - Telefone: "(11) 91234-5678"
6. Clica em **“Confirmar Cadastro”**.
7. Sistema confirma o cadastro, fornece o número de filiação e exibe mensagem de sucesso.

**Resultado Esperado:** Aluno é cadastrado com sucesso e número de filiação é fornecido.

---

## Caso de Uso: E2 - Consultar Aluno

**Descrição:** Consulta informações do aluno no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                                 |
|-------------|---------------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário insere CPF ou número de filiação válido e encontra o aluno.                      |
| Cenário 2   | **Aluno não encontrado:** Secretário insere CPF ou número de filiação inexistente.                            |
| Cenário 3   | **Campo de busca vazio:** Secretário não preenche o campo de busca e o sistema solicita o preenchimento.      |

---

### Tabela de Decisão

| **Condição**                              | **C1: CPF/Número válido fornecido** | **C2: CPF/Número inválido fornecido** | **C3: Campo de busca vazio**             |
|-------------------------------------------|--------------------------------------|----------------------------------------|-------------------------------------------|
| CPF ou número de filiação fornecido?      | Sim                                  | Sim                                    | Não                                       |
| CPF ou número está cadastrado no sistema? | Sim                                  | Não                                    | -                                         |
| **Resultado Esperado**                    | Aluno localizado e informações exibidas | Mensagem: "Aluno não encontrado"     | Mensagem: "Por favor, insira CPF ou número de filiação" |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário acessa o sistema na tela principal.
2. Seleciona a opção **“Consultar Aluno”**.
3. Sistema exibe a tela de consulta.
4. Secretário insere o CPF "123.456.789-10".
5. Clica em **“Buscar”**.
6. Sistema busca e exibe as informações do aluno correspondente.

**Resultado Esperado:** Informações do aluno são exibidas corretamente.

---

## Caso de Uso: E3 - Atualizar Dados do Aluno

**Descrição:** Atualiza as informações de um aluno no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário atualiza os dados do aluno com sucesso.                                      |
| Cenário 2   | **Dados inválidos fornecidos:** Secretário insere dados inválidos e o sistema solicita correções.         |
| Cenário 3   | **Dados obrigatórios ausentes:** Secretário deixa campos obrigatórios em branco.                          |
| Cenário 4   | **Aluno não encontrado:** Secretário tenta atualizar dados de um aluno inexistente no sistema.            |

---

### Tabela de Decisão

| **Condição**                             | **C1: Aluno existente e dados válidos** | **C2: Dados inválidos fornecidos** | **C3: Dados obrigatórios ausentes** | **C4: Aluno não encontrado** |
|------------------------------------------|------------------------------------------|------------------------------------|--------------------------------------|------------------------------|
| Aluno existe no sistema?                 | Sim                                      | Sim                                | Sim                                  | Não                          |
| Secretário preenche todos os campos?     | Sim                                      | Sim                                | Não                                  | -                            |
| Dados fornecidos são válidos?            | Sim                                      | Não                                | -                                    | -                            |
| **Resultado Esperado**                   | Dados atualizados com sucesso            | Sistema solicita correção dos dados | Sistema solicita preenchimento dos campos obrigatórios | Mensagem: "Aluno não encontrado" |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário acessa o sistema na tela principal.
2. Seleciona a opção **“Atualizar Aluno”**.
3. Sistema exibe a tela de consulta.
4. Secretário insere o número de filiação "2021001".
5. Clica em **“Buscar”**.
6. Sistema exibe os dados atuais do aluno.
7. Secretário altera o endereço para "Rua B, nº 200".
8. Clica em **“Confirmar Alterações”**.
9. Sistema salva as alterações e confirma o sucesso da operação.

**Resultado Esperado:** Dados do aluno são atualizados com sucesso no sistema.

---

## Caso de Uso: E4 - Excluir Aluno

**Descrição:** Remove um aluno do sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário exclui o aluno com sucesso.                                                  |
| Cenário 2   | **Operação cancelada:** Secretário decide não excluir o aluno após visualizar os dados.                   |
| Cenário 3   | **Aluno não encontrado:** Secretário tenta excluir um aluno que não está cadastrado no sistema.           |

---

### Tabela de Decisão

| **Condição**                           | **C1: Aluno existente e exclusão confirmada** | **C2: Aluno existente e exclusão cancelada** | **C3: Aluno não encontrado** |
|----------------------------------------|-----------------------------------------------|----------------------------------------------|------------------------------|
| Aluno existe no sistema?               | Sim                                           | Sim                                          | Não                          |
| Secretário confirma a exclusão?        | Sim                                           | Não                                          | -                            |
| **Resultado Esperado**                 | Aluno é excluído do sistema                   | Operação é cancelada, nenhum dado é alterado | Mensagem: "Aluno não encontrado" |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Seleciona a opção **“Excluir Aluno”**.
3. Sistema exibe a tela de consulta.
4. Secretário insere o número de filiação "2021002".
5. Clica em **“Buscar”**.
6. Sistema exibe os dados do aluno.
7. Secretário clica em **“Confirmar Exclusão”**.
8. Sistema exibe uma mensagem de confirmação.
9. Secretário confirma a exclusão.
10. Sistema remove o aluno e confirma o sucesso da operação.

**Resultado Esperado:** Aluno é removido do sistema com sucesso.

---

## Caso de Uso: E5 - Emitir Carteira de Filiado

**Descrição:** Emite a carteira de filiado do aluno.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                               |
|-------------|-------------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário emite a carteira de filiado com sucesso.                                       |
| Cenário 2   | **Dados incorretos:** Sistema detecta dados incorretos e solicita correção antes da emissão.                |
| Cenário 3   | **Aluno não cadastrado:** Secretário tenta emitir carteira para um aluno não existente no sistema.          |

---

### Tabela de Decisão

| **Condição**                              | **C1: Aluno cadastrado e dados corretos** | **C2: Dados incorretos** | **C3: Aluno não cadastrado** |
|-------------------------------------------|-------------------------------------------|--------------------------|------------------------------|
| Aluno está cadastrado no sistema?         | Sim                                       | Sim                      | Não                          |
| Dados do aluno estão corretos e atualizados? | Sim                                       | Não                      | -                            |
| **Resultado Esperado**                    | Carteira é emitida com sucesso            | Sistema solicita correção dos dados | Mensagem: "Aluno não cadastrado" |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Seleciona a opção **“Emitir Carteira”**.
3. Sistema exibe a tela de emissão de carteira.
4. Secretário insere o número de filiação "2021003".
5. Clica em **“Buscar”**.
6. Sistema exibe os dados do aluno e gera a prévia da carteira.
7. Secretário verifica que os dados estão corretos.
8. Clica em **“Confirmar Emissão”**.
9. Sistema emite a carteira e confirma a operação.

**Resultado Esperado:** Carteira de filiado é emitida com sucesso.

---

## Caso de Uso: E6 - Atualizar Professor

**Descrição:** Atualiza os dados pessoais de um professor previamente cadastrado no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário atualiza os dados do professor com sucesso.                                  |
| Cenário 2   | **Dados inválidos fornecidos:** Secretário insere dados inválidos e o sistema solicita correções.         |
| Cenário 3   | **Professor não encontrado:** Secretário tenta atualizar um professor que não está cadastrado no sistema. |
| Cenário 4   | **Dados obrigatórios ausentes:** Secretário deixa campos obrigatórios em branco.                          |

---

### Tabela de Decisão

| **Condição**                             | **C1: Professor existente e dados válidos** | **C2: Dados inválidos fornecidos** | **C3: Professor não encontrado** | **C4: Dados obrigatórios ausentes** |
|------------------------------------------|---------------------------------------------|------------------------------------|----------------------------------|--------------------------------------|
| Professor existe no sistema?             | Sim                                         | Sim                                | Não                              | Sim                                  |
| Secretário preenche todos os campos?     | Sim                                         | Sim                                | -                                | Não                                  |
| Dados fornecidos são válidos?            | Sim                                         | Não                                | -                                | -                                    |
| **Resultado Esperado**                   | Dados atualizados com sucesso               | Sistema solicita correção dos dados | Mensagem: "Professor não encontrado" | Sistema solicita preenchimento dos campos obrigatórios |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário acessa o sistema na tela principal.
2. Seleciona a opção **“Atualizar Professor”**.
3. Sistema exibe a tela de atualização de professores.
4. Secretário insere o número de registro do professor "P2021001".
5. Clica em **“Buscar”**.
6. Sistema exibe os dados atuais do professor.
7. Secretário altera o telefone para "(11) 99876-5432".
8. Clica em **“Atualizar Dados”**.
9. Sistema salva as alterações e confirma o sucesso da operação.

**Resultado Esperado:** Dados do professor são atualizados com sucesso no sistema.

---

## Caso de Uso: E7 - Adicionar Entidade

**Descrição:** Registra uma nova entidade no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário cadastra a entidade com sucesso.                                             |
| Cenário 2   | **Dados inválidos fornecidos:** Secretário insere dados inválidos e o sistema solicita correções.         |
| Cenário 3   | **Dados obrigatórios ausentes:** Secretário deixa campos obrigatórios em branco.                          |

---

### Tabela de Decisão

| **Condição**                             | **C1: Dados válidos fornecidos** | **C2: Dados inválidos fornecidos** | **C3: Dados obrigatórios ausentes** |
|------------------------------------------|----------------------------------|------------------------------------|--------------------------------------|
| Secretário preenche todos os campos?     | Sim                              | Sim                                | Não                                  |
| Dados fornecidos são válidos?            | Sim                              | Não                                | -                                    |
| **Resultado Esperado**                   | Entidade cadastrada com sucesso  | Sistema solicita correção dos dados | Sistema solicita preenchimento dos campos obrigatórios |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Seleciona a opção **“Cadastrar Entidade”**.
3. Sistema exibe a tela de cadastro de entidades.
4. Secretário preenche os seguintes dados válidos:
   - Nome da Entidade: "Academia XYZ"
   - Endereço: "Rua C, nº 300"
   - Telefone: "(11) 93456-7890"
   - CNPJ: "12.345.678/0001-90"
5. Clica em **“Confirmar Cadastro”**.
6. Sistema salva o cadastro da entidade e confirma a operação.

**Resultado Esperado:** Entidade é cadastrada com sucesso no sistema.

---

## Caso de Uso: E8 - Buscar Entidade

**Descrição:** Pesquisa por entidades cadastradas no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                                |
|-------------|--------------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário encontra a entidade buscada com sucesso.                                        |
| Cenário 2   | **Entidade não encontrada:** Secretário busca por uma entidade que não está cadastrada.                      |
| Cenário 3   | **Dados insuficientes:** Secretário fornece poucos dados e a busca retorna múltiplos resultados.             |

---

### Tabela de Decisão

| **Condição**                              | **C1: Entidade encontrada** | **C2: Entidade não encontrada** | **C3: Múltiplas entidades encontradas** |
|-------------------------------------------|-----------------------------|---------------------------------|------------------------------------------|
| Secretário fornece dados para a busca?    | Sim                         | Sim                             | Sim                                      |
| Entidade correspondente existe no sistema? | Sim                         | Não                             | Várias                                   |
| **Resultado Esperado**                    | Sistema exibe a entidade encontrada | Mensagem: "Entidade não encontrada" | Sistema exibe lista de entidades correspondentes |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Seleciona a opção **“Pesquisar Entidades”**.
3. Sistema exibe a tela de busca de entidades.
4. Secretário insere o nome "Academia XYZ".
5. Clica em **“Buscar”**.
6. Sistema localiza e exibe os dados da entidade correspondente.

**Resultado Esperado:** Dados da entidade são exibidos com sucesso.

---

## Caso de Uso: E9 - Atualizar Entidade

**Descrição:** Atualiza os dados de uma entidade previamente cadastrada no sistema.

### Cenários de Teste

| **Cenário** | **Descrição**                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------|
| Cenário 1   | **Fluxo normal:** Secretário atualiza os dados da entidade com sucesso.                                   |
| Cenário 2   | **Dados inválidos fornecidos:** Secretário insere dados inválidos e o sistema solicita correções.         |
| Cenário 3   | **Entidade não encontrada:** Secretário tenta atualizar uma entidade não cadastrada.                      |
| Cenário 4   | **Dados obrigatórios ausentes:** Secretário deixa campos obrigatórios em branco.                          |

---

### Tabela de Decisão

| **Condição**                             | **C1: Entidade existente e dados válidos** | **C2: Dados inválidos fornecidos** | **C3: Entidade não encontrada** | **C4: Dados obrigatórios ausentes** |
|------------------------------------------|--------------------------------------------|------------------------------------|---------------------------------|--------------------------------------|
| Entidade existe no sistema?              | Sim                                        | Sim                                | Não                             | Sim                                  |
| Secretário preenche todos os campos?     | Sim                                        | Sim                                | -                               | Não                                  |
| Dados fornecidos são válidos?            | Sim                                        | Não                                | -                               | -                                    |
| **Resultado Esperado**                   | Dados atualizados com sucesso              | Sistema solicita correção dos dados | Mensagem: "Entidade não encontrada" | Sistema solicita preenchimento dos campos obrigatórios |

---

### Roteiro de Teste (Exemplo do **Cenário 1**)

1. Secretário está na tela principal do sistema.
2. Seleciona a opção **“Atualizar Entidade”**.
3. Sistema exibe a tela de atualização de entidades.
4. Secretário insere o número de registro da entidade "E2021001".
5. Clica em **“Buscar”**.
6. Sistema exibe os dados atuais da entidade.
7. Secretário altera o endereço para "Rua D, nº 400".
8. Clica em **“Confirmar Alterações”**.
9. Sistema salva as alterações e confirma o sucesso da operação.

**Resultado Esperado:** Dados da entidade são atualizados com sucesso no sistema.

---

### Cenários de Teste Adicionais para Outros Casos de Uso

Caso você precise de cenários de teste, tabelas de decisão e roteiros de teste para os demais casos de uso (E6 a E9), siga o mesmo formato apresentado acima, adaptando as condições e resultados esperados conforme o comportamento específico de cada funcionalidade.

---

