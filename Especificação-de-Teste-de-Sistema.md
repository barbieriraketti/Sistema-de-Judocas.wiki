## Sumário

1. [Introdução](#introdução)
2. [Casos de Teste](#casos-de-teste)
   - [E1 - Adicionar Aluno](#e1---adicionar-aluno)
   - [E2 - Consultar Aluno](#e2---consultar-aluno)
   - [E3 - Atualizar Dados do Aluno](#e3---atualizar-dados-do-aluno)
   - [E4 - Excluir Aluno](#e4---excluir-aluno)
   - [E5 - Emitir Carteira de Filiado](#e5---emitir-carteira-de-filiado)
   - [E6 - Atualizar Professor](#e6---atualizar-professor)
   - [E7 - Adicionar Entidade](#e7---adicionar-entidade)
   - [E8 - Buscar Entidade](#e8---buscar-entidade)
   - [E9 - Atualizar Entidade](#e9---atualizar-entidade)
3. [Considerações Finais](#considerações-finais)

---



## Casos de Teste

### E1 - Adicionar Aluno

**Objetivo:** Verificar se o sistema permite o cadastro de um novo aluno corretamente, incluindo a validação de dados obrigatórios e inválidos.

#### Caso de Teste E1.1 - Cadastro de Aluno com Dados Válidos

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - A taxa de filiação foi paga.

- **Passos:**
  1. O secretário seleciona "Cadastrar Aluno".
  2. O sistema exibe o formulário de cadastro.
  3. O secretário insere todos os dados obrigatórios do aluno:
     - Nome completo
     - Data de nascimento
     - CPF
     - Endereço
     - Contato
     - Faixa atual
  4. O secretário clica em "Confirmar Cadastro".

- **Resultado Esperado:**
  - O sistema salva os dados do aluno.
  - Exibe uma confirmação de cadastro bem-sucedido.
  - Fornece o número de filiado do aluno.
  - Emite a carteira de filiado.

#### Caso de Teste E1.2 - Cadastro de Aluno com Dados Inválidos

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - A taxa de filiação foi paga.

- **Passos:**
  1. O secretário seleciona "Cadastrar Aluno".
  2. O sistema exibe o formulário de cadastro.
  3. O secretário insere dados inválidos (exemplo: CPF com formato incorreto).
  4. O secretário clica em "Confirmar Cadastro".

- **Resultado Esperado:**
  - O sistema exibe mensagens de erro indicando os campos com dados inválidos.
  - Solicita a correção dos dados.
  - Não permite prosseguir até que os dados sejam corrigidos.

#### Caso de Teste E1.3 - Cadastro de Aluno com Dados Obrigatórios Ausentes

- **Pré-condições:** Mesmas do caso E1.1.

- **Passos:**
  1. O secretário seleciona "Cadastrar Aluno".
  2. O sistema exibe o formulário de cadastro.
  3. O secretário deixa campos obrigatórios em branco (exemplo: Nome ou CPF).
  4. O secretário clica em "Confirmar Cadastro".

- **Resultado Esperado:**
  - O sistema destaca os campos obrigatórios não preenchidos.
  - Exibe mensagens solicitando o preenchimento desses campos.
  - Não permite o cadastro enquanto os campos obrigatórios não forem preenchidos.

---

### E2 - Consultar Aluno

**Objetivo:** Verificar se o sistema permite a consulta de alunos cadastrados, exibindo as informações corretamente.

#### Caso de Teste E2.1 - Consulta de Aluno Existente por Nome

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - Existe pelo menos um aluno cadastrado com o nome "João Silva".

- **Passos:**
  1. O secretário seleciona "Consultar Aluno".
  2. O sistema exibe a tela de consulta.
  3. O secretário insere "João Silva" no campo de nome.
  4. O secretário clica em "Buscar".

- **Resultado Esperado:**
  - O sistema exibe uma lista de alunos com o nome "João Silva".
  - Ao selecionar o aluno, são exibidas todas as informações cadastradas.

#### Caso de Teste E2.2 - Consulta de Aluno por Número de Filiação

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - Existe um aluno com o número de filiação "12345".

- **Passos:**
  1. O secretário seleciona "Consultar Aluno".
  2. O sistema exibe a tela de consulta.
  3. O secretário insere "12345" no campo de número de filiação.
  4. O secretário clica em "Buscar".

- **Resultado Esperado:**
  - O sistema exibe as informações do aluno correspondente ao número de filiação.

#### Caso de Teste E2.3 - Consulta de Aluno Não Existente

- **Pré-condições:** Mesmas do caso E2.1.

- **Passos:**
  1. O secretário seleciona "Consultar Aluno".
  2. O sistema exibe a tela de consulta.
  3. O secretário insere "Maria Souza" (aluno não cadastrado).
  4. O secretário clica em "Buscar".

- **Resultado Esperado:**
  - O sistema informa que nenhum aluno foi encontrado com os dados fornecidos.
  - Oferece a opção de realizar uma nova busca.

---

### E3 - Atualizar Dados do Aluno

**Objetivo:** Verificar se o sistema permite a atualização dos dados de um aluno já cadastrado, incluindo a validação de dados.

#### Caso de Teste E3.1 - Atualização de Dados com Informações Válidas

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - O aluno "João Silva" está cadastrado.

- **Passos:**
  1. O secretário seleciona "Atualizar Aluno".
  2. O sistema exibe a tela de consulta.
  3. O secretário localiza "João Silva".
  4. O sistema exibe os dados atuais do aluno.
  5. O secretário altera o endereço do aluno.
  6. O secretário clica em "Confirmar Alteração".

- **Resultado Esperado:**
  - O sistema salva as alterações.
  - Exibe uma mensagem de confirmação da atualização.

#### Caso de Teste E3.2 - Atualização com Dados Inválidos

- **Pré-condições:** Mesmas do caso E3.1.

- **Passos:**
  1. Seguir os passos 1 a 5 do caso E3.1.
  2. O secretário insere um CPF inválido.
  3. O secretário clica em "Confirmar Alteração".

- **Resultado Esperado:**
  - O sistema exibe uma mensagem de erro indicando o dado inválido.
  - Solicita a correção antes de prosseguir.

---

### E4 - Excluir Aluno

**Objetivo:** Verificar se o sistema permite a exclusão de um aluno cadastrado, garantindo confirmação antes da remoção.

#### Caso de Teste E4.1 - Exclusão de Aluno com Confirmação

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - O aluno "João Silva" está cadastrado.

- **Passos:**
  1. O secretário seleciona "Excluir Aluno".
  2. O sistema exibe a tela de consulta.
  3. O secretário localiza "João Silva".
  4. O sistema exibe os dados do aluno.
  5. O secretário clica em "Confirmar Exclusão".
  6. O sistema solicita confirmação da exclusão.
  7. O secretário confirma a operação.

- **Resultado Esperado:**
  - O sistema remove o aluno do cadastro.
  - Exibe uma mensagem confirmando a exclusão.

#### Caso de Teste E4.2 - Cancelamento da Exclusão

- **Pré-condições:** Mesmas do caso E4.1.

- **Passos:**
  1. Seguir os passos 1 a 6 do caso E4.1.
  2. O secretário cancela a operação na tela de confirmação.

- **Resultado Esperado:**
  - O sistema não realiza nenhuma alteração.
  - Retorna à tela anterior.

---

### E5 - Emitir Carteira de Filiado

**Objetivo:** Verificar se o sistema gera e emite corretamente a carteira de filiado de um aluno.

#### Caso de Teste E5.1 - Emissão de Carteira com Dados Corretos

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - O aluno "João Silva" está cadastrado com todos os dados corretos.

- **Passos:**
  1. O secretário seleciona "Emitir Carteira".
  2. O sistema gera a carteira com os dados do aluno.
  3. O sistema exibe a prévia da carteira.
  4. O secretário verifica os dados e clica em "Confirmar Emissão".

- **Resultado Esperado:**
  - O sistema emite a carteira de filiado.
  - Exibe uma mensagem de sucesso.

#### Caso de Teste E5.2 - Emissão de Carteira com Dados Incorretos

- **Pré-condições:** Mesmas do caso E5.1, porém com dados incorretos no cadastro.

- **Passos:**
  1. Seguir os passos 1 a 3 do caso E5.1.
  2. O sistema detecta dados incorretos na prévia.
  3. O sistema exibe mensagens indicando os dados a serem corrigidos.
  4. O secretário clica em "Corrigir Dados".
  5. O sistema direciona para a tela de atualização do aluno.

- **Resultado Esperado:**
  - O sistema impede a emissão até que os dados sejam corrigidos.
  - Permite a atualização dos dados.

---

### E6 - Atualizar Professor

**Objetivo:** Verificar se o sistema permite a atualização dos dados de um professor cadastrado.

#### Caso de Teste E6.1 - Atualização de Professor com Número de Registro

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - O professor com número de registro "P123" está cadastrado.

- **Passos:**
  1. O secretário seleciona "Atualizar Professor".
  2. O sistema exibe a tela de atualização.
  3. O secretário insere "P123" no campo de número de registro.
  4. O sistema exibe os dados do professor.
  5. O secretário atualiza o endereço do professor.
  6. O secretário clica em "Atualizar Dados".

- **Resultado Esperado:**
  - O sistema salva as alterações.
  - Exibe uma mensagem de confirmação.

#### Caso de Teste E6.2 - Atualização de Professor sem Número de Registro

- **Pré-condições:** Mesmas do caso E6.1.

- **Passos:**
  1. O secretário seleciona "Atualizar Professor".
  2. O sistema exibe a tela de atualização.
  3. O secretário não sabe o número de registro e clica em "Procurar Professor".
  4. O sistema exibe a tela de busca.
  5. O secretário insere o nome "Carlos Souza".
  6. O sistema exibe a lista de professores correspondentes.
  7. O secretário seleciona o professor desejado.
  8. Seguir os passos 5 e 6 do caso E6.1.

- **Resultado Esperado:**
  - O sistema salva as alterações.
  - Exibe uma mensagem de confirmação.

---

### E7 - Adicionar Entidade

**Objetivo:** Verificar se o sistema permite o cadastro de uma nova entidade (academia ou clube).

#### Caso de Teste E7.1 - Cadastro de Entidade com Dados Válidos

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.

- **Passos:**
  1. O secretário seleciona "Cadastrar Entidade".
  2. O sistema exibe o formulário de cadastro.
  3. O secretário insere todos os dados obrigatórios:
     - Nome da entidade
     - CNPJ
     - Endereço
     - Contato
  4. O secretário clica em "Confirmar Cadastro".

- **Resultado Esperado:**
  - O sistema salva os dados da entidade.
  - Exibe uma confirmação de cadastro bem-sucedido.

#### Caso de Teste E7.2 - Cadastro de Entidade com Dados Inválidos

- **Pré-condições:** Mesmas do caso E7.1.

- **Passos:**
  1. Seguir os passos 1 a 3 do caso E7.1, inserindo um CNPJ inválido.
  2. O secretário clica em "Confirmar Cadastro".

- **Resultado Esperado:**
  - O sistema exibe mensagens de erro indicando o CNPJ inválido.
  - Solicita a correção antes de prosseguir.

---

### E8 - Buscar Entidade

**Objetivo:** Verificar se o sistema permite a busca de entidades cadastradas, exibindo as informações corretamente.

#### Caso de Teste E8.1 - Busca de Entidade por Nome

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - Existe uma entidade chamada "Academia Central".

- **Passos:**
  1. O secretário seleciona "Pesquisar Entidades".
  2. O sistema exibe a tela de busca.
  3. O secretário insere "Academia Central" no campo de nome.
  4. O secretário clica em "Buscar".

- **Resultado Esperado:**
  - O sistema exibe a entidade "Academia Central" com seus dados.

#### Caso de Teste E8.2 - Busca de Entidade Não Cadastrada

- **Pré-condições:** Mesmas do caso E8.1.

- **Passos:**
  1. O secretário seleciona "Pesquisar Entidades".
  2. O sistema exibe a tela de busca.
  3. O secretário insere "Clube XYZ" (não cadastrado).
  4. O secretário clica em "Buscar".

- **Resultado Esperado:**
  - O sistema informa que nenhuma entidade foi encontrada.
  - Oferece a opção de realizar uma nova busca.

---

### E9 - Atualizar Entidade

**Objetivo:** Verificar se o sistema permite a atualização dos dados de uma entidade cadastrada.

#### Caso de Teste E9.1 - Atualização de Entidade com Número de Registro

- **Pré-condições:**
  - O secretário está autenticado e na tela principal do sistema.
  - A entidade com número de registro "E456" está cadastrada.

- **Passos:**
  1. O secretário seleciona "Atualizar Entidade".
  2. O sistema exibe a tela de atualização.
  3. O secretário insere "E456" no campo de número de registro.
  4. O sistema exibe os dados da entidade.
  5. O secretário atualiza o endereço.
  6. O secretário clica em "Confirmar Alteração".

- **Resultado Esperado:**
  - O sistema salva as alterações.
  - Exibe uma mensagem de confirmação.

#### Caso de Teste E9.2 - Atualização de Entidade sem Número de Registro

- **Pré-condições:** Mesmas do caso E9.1.

- **Passos:**
  1. O secretário seleciona "Atualizar Entidade".
  2. O sistema exibe a tela de atualização.
  3. O secretário não sabe o número de registro e clica em "Procurar Entidade".
  4. O sistema exibe a tela de busca.
  5. O secretário insere "Academia Central".
  6. O sistema exibe a lista de entidades correspondentes.
  7. O secretário seleciona a entidade desejada.
  8. Seguir os passos 5 e 6 do caso E9.1.

- **Resultado Esperado:**
  - O sistema salva as alterações.
  - Exibe uma mensagem de confirmação.

---

Considerações Finais
Este documento visa garantir que todas as funcionalidades críticas do Sistema de Gestão de Judô sejam testadas de forma abrangente, assegurando a qualidade e a confiabilidade do sistema antes de sua implantação.