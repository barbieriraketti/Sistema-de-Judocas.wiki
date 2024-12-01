# Especificação de Teste de Sistema - Sistema de Gestão de Judô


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

Os demais casos seguem o mesmo padrão, descrevendo os objetivos, pré-condições, passos e resultados esperados para cada funcionalidade descrita.

**[Consulte o documento completo para mais casos de teste.](#)**  
