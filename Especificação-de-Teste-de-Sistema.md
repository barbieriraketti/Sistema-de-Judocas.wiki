## Sumário

1. [Introdução](#introdução)
2. [Casos de Teste](#casos-de-teste)
   - [E1 - Adicionar Aluno](#e1---adicionar-aluno)
     - [E1.1 - Cadastro de Aluno com Dados Válidos](#e11---cadastro-de-aluno-com-dados-válidos)
     - [E1.2 - Cadastro de Aluno com Dados Inválidos](#e12---cadastro-de-aluno-com-dados-inválidos)
     - [E1.3 - Cadastro de Aluno com Dados Obrigatórios Ausentes](#e13---cadastro-de-aluno-com-dados-obrigatórios-ausentes)
   - [E2 - Consultar Aluno](#e2---consultar-aluno)
     - [E2.1 - Consulta de Aluno Existente por Nome](#e21---consulta-de-aluno-existente-por-nome)
     - [E2.2 - Consulta de Aluno por Número de Filiação](#e22---consulta-de-aluno-por-número-de-filiação)
     - [E2.3 - Consulta de Aluno Não Existente](#e23---consulta-de-aluno-não-existente)
   - [E3 - Atualizar Dados do Aluno](#e3---atualizar-dados-do-aluno)
     - [E3.1 - Atualização de Dados com Informações Válidas](#e31---atualização-de-dados-com-informações-válidas)
     - [E3.2 - Atualização com Dados Inválidos](#e32---atualização-com-dados-inválidos)
   - [E4 - Excluir Aluno](#e4---excluir-aluno)
     - [E4.1 - Exclusão de Aluno com Confirmação](#e41---exclusão-de-aluno-com-confirmação)
     - [E4.2 - Cancelamento da Exclusão](#e42---cancelamento-da-exclusão)
   - [E5 - Emitir Carteira de Filiado](#e5---emitir-carteira-de-filiado)
     - [E5.1 - Emissão de Carteira com Dados Corretos](#e51---emissão-de-carteira-com-dados-corretos)
     - [E5.2 - Emissão de Carteira com Dados Incorretos](#e52---emissão-de-carteira-com-dados-incorretos)
   - [E6 - Atualizar Professor](#e6---atualizar-professor)
     - [E6.1 - Atualização de Professor com Número de Registro](#e61---atualização-de-professor-com-número-de-registro)
     - [E6.2 - Atualização de Professor sem Número de Registro](#e62---atualização-de-professor-sem-número-de-registro)
   - [E7 - Adicionar Entidade](#e7---adicionar-entidade)
     - [E7.1 - Cadastro de Entidade com Dados Válidos](#e71---cadastro-de-entidade-com-dados-válidos)
     - [E7.2 - Cadastro de Entidade com Dados Inválidos](#e72---cadastro-de-entidade-com-dados-inválidos)
   - [E8 - Buscar Entidade](#e8---buscar-entidade)
     - [E8.1 - Busca de Entidade por Nome](#e81---busca-de-entidade-por-nome)
     - [E8.2 - Busca de Entidade Não Cadastrada](#e82---busca-de-entidade-não-cadastrada)
   - [E9 - Atualizar Entidade](#e9---atualizar-entidade)
     - [E9.1 - Atualização de Entidade com Número de Registro](#e91---atualização-de-entidade-com-número-de-registro)
     - [E9.2 - Atualização de Entidade sem Número de Registro](#e92---atualização-de-entidade-sem-número-de-registro)

## Casos de Teste

### E1 - Adicionar Aluno

**Objetivo:** Verificar se o sistema permite o cadastro de um novo aluno corretamente, incluindo a validação de dados obrigatórios e inválidos.

#### E1.1 - Cadastro de Aluno com Dados Válidos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E1.1.1 | Cadastro bem-sucedido de aluno         | Dados completos e válidos do aluno            | Clicar em "Confirmar Cadastro"          | Aluno cadastrado com sucesso e carteira emitida     |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Todos os dados obrigatórios são válidos | Salvar dados do aluno          | Cadastro realizado com sucesso        |
| Taxa de filiação paga                  | Emitir carteira de filiado     | Carteira emitida                      |

#### E1.2 - Cadastro de Aluno com Dados Inválidos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E1.2.1 | Cadastro de aluno com CPF inválido      | CPF com formato incorreto                    | Clicar em "Confirmar Cadastro"          | Mensagem de erro para CPF inválido                  |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| CPF com formato incorreto            | Exibir mensagem de erro       | Cadastro não realizado                |
| Dados inválidos em outros campos      | Exibir mensagens de erro      | Solicitar correção dos dados          |

#### E1.3 - Cadastro de Aluno com Dados Obrigatórios Ausentes

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E1.3.1 | Cadastro de aluno sem preencher CPF    | Campos obrigatórios como CPF em branco        | Clicar em "Confirmar Cadastro"          | Mensagem de erro para campos obrigatórios faltando  |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Campos obrigatórios não preenchidos   | Exibir mensagens de erro      | Cadastro não realizado                |
| Tentativa de prosseguir sem preencher | Impedir avanço e solicitar preenchimento | Cadastro bloqueado até correção |

---

### E2 - Consultar Aluno

**Objetivo:** Verificar se o sistema permite a consulta de alunos cadastrados, exibindo as informações corretamente.

#### E2.1 - Consulta de Aluno Existente por Nome

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E2.1.1 | Consulta de aluno por nome existente   | Nome "João Silva"                             | Clicar em "Buscar"                      | Lista com alunos "João Silva" exibida               |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Nome do aluno existe                  | Exibir lista de alunos        | Mostrar informações detalhadas do aluno|
| Nome do aluno não existe              | Exibir mensagem de não encontrado | Nenhum aluno exibido                 |

#### E2.2 - Consulta de Aluno por Número de Filiação

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E2.2.1 | Consulta de aluno por número de filiação | Número de filiação "12345"                     | Clicar em "Buscar"                      | Informações do aluno correspondente exibidas        |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Número de filiação válido e existente | Exibir dados do aluno         | Mostrar informações detalhadas do aluno|
| Número de filiação inexistente        | Exibir mensagem de não encontrado | Nenhum aluno exibido                 |

#### E2.3 - Consulta de Aluno Não Existente

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E2.3.1 | Consulta de aluno inexistente         | Nome "Maria Souza" (não cadastrado)           | Clicar em "Buscar"                      | Mensagem informando que nenhum aluno foi encontrado |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Aluno não cadastrado                  | Exibir mensagem de erro       | Nenhum aluno exibido                  |
| Opcional: Oferecer nova busca         | Permitir nova tentativa       | Usuário pode realizar nova consulta    |

---

### E3 - Atualizar Dados do Aluno

**Objetivo:** Verificar se o sistema permite a atualização dos dados de um aluno já cadastrado, incluindo a validação de dados.

#### E3.1 - Atualização de Dados com Informações Válidas

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E3.1.1 | Atualização bem-sucedida de dados      | Novos dados válidos (e.g., endereço atualizado) | Clicar em "Confirmar Alteração"          | Dados do aluno atualizados e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Dados de entrada válidos              | Salvar alterações             | Atualização realizada com sucesso     |
| Todas as pré-condições atendidas      | Exibir mensagem de sucesso    | Confirmação exibida                   |

#### E3.2 - Atualização com Dados Inválidos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E3.2.1 | Atualização com CPF inválido           | CPF com formato incorreto                    | Clicar em "Confirmar Alteração"          | Mensagem de erro para CPF inválido e solicitação de correção |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| CPF inválido                          | Exibir mensagem de erro       | Solicitar correção dos dados          |
| Outros dados inválidos                | Exibir mensagens de erro      | Impedir atualização até correção       |

---

### E4 - Excluir Aluno

**Objetivo:** Verificar se o sistema permite a exclusão de um aluno cadastrado, garantindo confirmação antes da remoção.

#### E4.1 - Exclusão de Aluno com Confirmação

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E4.1.1 | Exclusão bem-sucedida de aluno         | Seleção do aluno "João Silva"                 | Confirmar exclusão                      | Aluno removido do sistema e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Confirmação da exclusão                | Remover aluno                 | Aluno excluído com sucesso            |
| Todas as pré-condições atendidas      | Exibir mensagem de sucesso    | Confirmação exibida                   |

#### E4.2 - Cancelamento da Exclusão

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E4.2.1 | Cancelamento da operação de exclusão   | Seleção do aluno "João Silva"                 | Cancelar na confirmação                 | Nenhuma alteração realizada e retorno à tela anterior |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Cancelamento da exclusão              | Não remover aluno             | Nenhuma alteração no sistema          |
| Todas as pré-condições atendidas      | Retornar à tela anterior      | Operação de exclusão cancelada        |

---

### E5 - Emitir Carteira de Filiado

**Objetivo:** Verificar se o sistema gera e emite corretamente a carteira de filiado de um aluno.

#### E5.1 - Emissão de Carteira com Dados Corretos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E5.1.1 | Emissão bem-sucedida de carteira       | Dados completos e corretos do aluno           | Clicar em "Confirmar Emissão"           | Carteira emitida e mensagem de sucesso exibida     |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Dados do aluno são válidos            | Gerar e emitir carteira       | Carteira emitida com sucesso          |
| Todas as pré-condições atendidas      | Exibir mensagem de sucesso    | Confirmação exibida                   |

#### E5.2 - Emissão de Carteira com Dados Incorretos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E5.2.1 | Emissão de carteira com dados incorretos | Dados incorretos no cadastro do aluno         | Clicar em "Confirmar Emissão"           | Mensagens de erro exibidas e redirecionamento para correção |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Dados do aluno estão incorretos        | Exibir mensagens de erro      | Impedir emissão da carteira           |
| Solicitação de correção                | Redirecionar para atualização | Permitir correção dos dados            |

---

### E6 - Atualizar Professor

**Objetivo:** Verificar se o sistema permite a atualização dos dados de um professor cadastrado.

#### E6.1 - Atualização de Professor com Número de Registro

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E6.1.1 | Atualização bem-sucedida com registro   | Número de registro "P123" e novos dados válidos | Clicar em "Atualizar Dados"             | Dados do professor atualizados e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Número de registro válido             | Buscar e exibir dados         | Dados do professor exibidos           |
| Dados de entrada válidos              | Salvar alterações             | Atualização realizada com sucesso     |

#### E6.2 - Atualização de Professor sem Número de Registro

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E6.2.1 | Atualização sem número de registro    | Nome "Carlos Souza" e novos dados válidos     | Selecionar "Procurar Professor" e "Buscar" | Dados do professor selecionado atualizados e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Nome do professor fornecido           | Buscar e exibir lista         | Lista de professores correspondentes  |
| Seleção de professor na lista         | Exibir dados do professor     | Dados do professor selecionado exibidos|
| Dados de entrada válidos              | Salvar alterações             | Atualização realizada com sucesso     |

---

### E7 - Adicionar Entidade

**Objetivo:** Verificar se o sistema permite o cadastro de uma nova entidade (academia ou clube).

#### E7.1 - Cadastro de Entidade com Dados Válidos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E7.1.1 | Cadastro bem-sucedido de entidade      | Dados completos e válidos da entidade         | Clicar em "Confirmar Cadastro"          | Entidade cadastrada com sucesso e mensagem exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Dados da entidade são válidos          | Salvar dados da entidade      | Cadastro realizado com sucesso        |
| Todas as pré-condições atendidas      | Exibir mensagem de sucesso    | Confirmação exibida                   |

#### E7.2 - Cadastro de Entidade com Dados Inválidos

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E7.2.1 | Cadastro de entidade com CNPJ inválido  | CNPJ com formato incorreto                    | Clicar em "Confirmar Cadastro"          | Mensagens de erro para CNPJ inválido exibidas      |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| CNPJ inválido                          | Exibir mensagem de erro       | Cadastro não realizado                |
| Dados inválidos em outros campos        | Exibir mensagens de erro      | Solicitar correção dos dados          |

---

### E8 - Buscar Entidade

**Objetivo:** Verificar se o sistema permite a busca de entidades cadastradas, exibindo as informações corretamente.

#### E8.1 - Busca de Entidade por Nome

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E8.1.1 | Busca de entidade existente por nome    | Nome "Academia Central"                       | Clicar em "Buscar"                      | Dados da entidade "Academia Central" exibidos       |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Nome da entidade existe               | Exibir dados da entidade      | Informações detalhadas exibidas        |
| Nome da entidade não existe           | Exibir mensagem de erro       | Nenhuma entidade exibida               |

#### E8.2 - Busca de Entidade Não Cadastrada

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E8.2.1 | Busca de entidade inexistente          | Nome "Clube XYZ" (não cadastrado)             | Clicar em "Buscar"                      | Mensagem informando que nenhuma entidade foi encontrada |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Entidade não cadastrada               | Exibir mensagem de erro       | Nenhuma entidade exibida               |
| Opcional: Oferecer nova busca         | Permitir nova tentativa       | Usuário pode realizar nova busca       |

---

### E9 - Atualizar Entidade

**Objetivo:** Verificar se o sistema permite a atualização dos dados de uma entidade cadastrada.

#### E9.1 - Atualização de Entidade com Número de Registro

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E9.1.1 | Atualização bem-sucedida com registro   | Número de registro "E456" e novos dados válidos | Clicar em "Confirmar Alteração"          | Dados da entidade atualizados e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Número de registro válido             | Buscar e exibir dados         | Dados da entidade exibidos            |
| Dados de entrada válidos              | Salvar alterações             | Atualização realizada com sucesso     |

#### E9.2 - Atualização de Entidade sem Número de Registro

##### Cenário de Teste

| **ID** | **Descrição**                          | **Entrada**                                   | **Ação**                                | **Resultado Esperado**                              |
|--------|----------------------------------------|-----------------------------------------------|-----------------------------------------|-----------------------------------------------------|
| E9.2.1 | Atualização sem número de registro    | Nome "Academia Central" e novos dados válidos | Selecionar "Procurar Entidade" e "Buscar" | Dados da entidade selecionada atualizados e mensagem de confirmação exibida |

##### Tabela de Decisão

| **Condições**                         | **Ações**                     | **Resultado**                         |
|---------------------------------------|-------------------------------|---------------------------------------|
| Nome da entidade fornecido            | Buscar e exibir lista         | Lista de entidades correspondentes    |
| Seleção de entidade na lista          | Exibir dados da entidade      | Dados da entidade selecionada exibidos|
| Dados de entrada válidos              | Salvar alterações             | Atualização realizada com sucesso     |

---