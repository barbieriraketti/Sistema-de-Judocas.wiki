# Especificação de Teste de Sistema

## Índice

- [CSU | E1 - Adicionar Aluno](#csu--e1---adicionar-aluno)
- [CSU | E2 - Buscar Aluno](#csu--e2---buscar-aluno)
- [CSU | E3 – Atualizar Aluno](#csu--e3---atualizar-aluno)
- [CSU | E4 - Adicionar Professor](#csu--e4---adicionar-professor)
- [CSU | E5 - Buscar Professor](#csu--e5---buscar-professor)
- [CSU | E6 – Atualizar Professor](#csu--e6---atualizar-professor)
- [CSU | E7 - Adicionar Entidade](#csu--e7---adicionar-entidade)
- [CSU | E8 - Buscar Entidade](#csu--e8---buscar-entidade)
- [CSU | E9 - Atualizar Entidade](#csu--e9---atualizar-entidade)
- [Resumo das CSUs](#resumo-das-csus)

---

## CSU | E1 - Adicionar Aluno

### Tabela de Cenário

| Cenários    | Sequência                                   |
|-------------|---------------------------------------------|
| Cenário 01  | Fluxo Principal                             |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 6.a      |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 6.b      |

### Tabela de Decisão

| Decisão            | Cenário 01             | Cenário 02                                     | Cenário 03                                   |
|--------------------|------------------------|------------------------------------------------|----------------------------------------------|
| **Dados do Aluno** | Válidos                | Inválidos                                      | Faltando                                     |
| **Pós-condição**   | Cadastrado             | Erro: dados inválidos, solicita correção        | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o aluno não esteja cadastrado.
2. **Executar o teste com dados válidos**:
   - Inserir os dados do aluno.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema confirma a filiação e fornece o número de filiado.

#### Cenário 02

1. **Assegurar** que o aluno não esteja cadastrado.
2. **Executar o teste com dados inválidos**:
   - Inserir dados inválidos.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando dados válidos.

#### Cenário 03

1. **Assegurar** que o aluno não esteja cadastrado.
2. **Executar o teste com dados incompletos**:
   - Inserir dados, omitindo campos obrigatórios.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E2 - Buscar Aluno

### Tabela de Cenário

| Cenários    | Sequência                                   |
|-------------|---------------------------------------------|
| Cenário 01  | Fluxo Principal                             |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 4.a      |

### Tabela de Decisão

| Decisão            | Cenário 01       | Cenário 02                                         |
|--------------------|------------------|----------------------------------------------------|
| **Dados do Aluno** | Encontrado       | Não encontrado                                     |
| **Pós-condição**   | Exibe dados do aluno | Erro: aluno não encontrado, solicita nova pesquisa |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o aluno está cadastrado.
2. **Executar o teste de busca com dados válidos**:
   - Inserir dados do aluno.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema exibe a lista de possíveis alunos.

#### Cenário 02

1. **Buscar** um aluno inexistente.
2. **Executar o teste de busca**:
   - Inserir dados de um aluno não cadastrado.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema informa que o aluno não foi encontrado.

---

## CSU | E3 – Atualizar Aluno

### Tabela de Cenário

| Cenários    | Sequência                                         |
|-------------|---------------------------------------------------|
| Cenário 01  | Fluxo Principal                                   |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 3.a            |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 6.a            |
| Cenário 04  | Fluxo Principal → Fluxo Alternativo 6.b            |

### Tabela de Decisão

| Decisão            | Cenário 01             | Cenário 02                          | Cenário 03                                     | Cenário 04                                      |
|--------------------|------------------------|-------------------------------------|------------------------------------------------|-------------------------------------------------|
| **Dados do Aluno** | Localizado e válidos   | Não localizado                      | Inválidos                                      | Faltando                                        |
| **Pós-condição**   | Atualização confirmada | Procura Aluno com outros dados       | Erro: dados inválidos, solicita correção        | Erro: faltando dados, solicita preenchimento obrigatório |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o aluno está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do aluno.
   - Inserir novos dados válidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema confirma a atualização.

#### Cenário 02

1. **Assegurar** que o aluno está cadastrado.
2. **Executar o teste de consulta**:
   - Clicar em "`Procurar Aluno`".
   - Inserir informações conhecidas sobre o aluno.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema retorna uma lista com os possíveis alunos.

#### Cenário 03

1. **Assegurar** que o aluno está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do aluno.
   - Inserir dados inválidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando correção dos dados.

#### Cenário 04

1. **Assegurar** que o aluno está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do aluno.
   - Omitir dados obrigatórios.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E4 - Adicionar Professor

### Tabela de Cenário

| Cenários    | Sequência                                         |
|-------------|---------------------------------------------------|
| Cenário 01  | Fluxo Principal                                   |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 4.4.a          |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 7.a            |
| Cenário 04  | Fluxo Principal → Fluxo Alternativo 7.b            |

### Tabela de Decisão

| Decisão               | Cenário 01         | Cenário 02                           | Cenário 03                                    | Cenário 04                                        |
|-----------------------|--------------------|--------------------------------------|-----------------------------------------------|---------------------------------------------------|
| **Dados do Professor**| Encontrado e válidos | Não encontrado                       | Inválidos                                     | Faltando                                          |
| **Pós-condição**      | Professor cadastrado | Erro: professor não encontrado       | Erro: dados inválidos, solicita correção        | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o professor não esteja cadastrado.
2. **Executar o teste com dados válidos**:
   - Clicar em "`Cadastrar Entidade`".
   - Inserir os dados da entidade.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema confirma o cadastro da entidade.

#### Cenário 02

1. **Buscar** um professor inexistente.
2. **Executar o teste de busca**:
   - Inserir dados de um professor não cadastrado.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema informa que o professor não foi encontrado.

#### Cenário 03

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do professor.
   - Inserir dados inválidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando correção dos dados.

#### Cenário 04

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do professor.
   - Omitir dados obrigatórios.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E5 - Buscar Professor

### Tabela de Cenário

| Cenários    | Sequência                                     |
|-------------|-----------------------------------------------|
| Cenário 01  | Fluxo Principal                               |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 4.a        |

### Tabela de Decisão

| Decisão               | Cenário 01       | Cenário 02                                         |
|-----------------------|------------------|----------------------------------------------------|
| **Dados do Professor**| Encontrado       | Não encontrado                                     |
| **Pós-condição**      | Exibe dados do professor | Erro: professor não encontrado, solicita nova pesquisa |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de busca com dados válidos**:
   - Inserir dados do professor.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema exibe a lista de possíveis professores.

#### Cenário 02

1. **Buscar** um professor inexistente.
2. **Executar o teste de busca**:
   - Inserir dados de um professor não cadastrado.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema informa que o professor não foi encontrado.

---

## CSU | E6 – Atualizar Professor

### Tabela de Cenário

| Cenários    | Sequência                                         |
|-------------|---------------------------------------------------|
| Cenário 01  | Fluxo Principal                                   |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 3.a            |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 6.a            |
| Cenário 04  | Fluxo Principal → Fluxo Alternativo 6.b            |

### Tabela de Decisão

| Decisão               | Cenário 01           | Cenário 02                          | Cenário 03                                     | Cenário 04                                      |
|-----------------------|----------------------|-------------------------------------|------------------------------------------------|-------------------------------------------------|
| **Dados do Professor**| Localizado e válidos | Não localizado                      | Inválidos                                      | Faltando                                        |
| **Pós-condição**      | Atualização confirmada | Erro: professor não encontrado       | Erro: dados inválidos, solicita correção        | Erro: faltando dados, solicita preenchimento obrigatório |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do professor.
   - Inserir novos dados válidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema confirma a atualização.

#### Cenário 02

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de consulta**:
   - Clicar em "`Procurar Professor`".
   - Inserir informações conhecidas sobre o professor.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema retorna uma lista com os possíveis professores.

#### Cenário 03

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do professor.
   - Inserir dados inválidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando correção dos dados.

#### Cenário 04

1. **Assegurar** que o professor está cadastrado.
2. **Executar o teste de atualização**:
   - Inserir número de registro do professor.
   - Omitir dados obrigatórios.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E7 - Adicionar Entidade

### Tabela de Cenário

| Cenários    | Sequência                                     |
|-------------|-----------------------------------------------|
| Cenário 01  | Fluxo Principal                               |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 5.a        |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 5.b        |

### Tabela de Decisão

| Decisão               | Cenário 01         | Cenário 02                   | Cenário 03                   | Cenário 04                              |
|-----------------------|--------------------|------------------------------|------------------------------|-----------------------------------------|
| **Dados da Entidade** | Dados válidos      | Dados duplicados             | Dados inválidos              | Faltando                                |
| **Pós-condição**      | Entidade cadastrada | Erro: entidade já cadastrada | Erro: dados inválidos, solicita correção | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que a entidade não esteja cadastrada.
2. **Executar o teste com dados válidos**:
   - Clicar em "`Cadastrar Entidade`".
   - Inserir os dados da entidade.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema confirma o cadastro da entidade.

#### Cenário 02

1. **Assegurar** que a entidade não esteja cadastrada.
2. **Executar o teste com dados duplicados**:
   - Inserir dados de uma entidade já cadastrada.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema exibe uma mensagem de erro informando que a entidade já está cadastrada.

#### Cenário 03

1. **Assegurar** que a entidade não esteja cadastrada.
2. **Executar o teste com dados inválidos**:
   - Inserir dados inválidos.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando dados válidos.

#### Cenário 04

1. **Assegurar** que a entidade não esteja cadastrada.
2. **Executar o teste com dados incompletos**:
   - Inserir dados, omitindo campos obrigatórios.
   - Clicar em "`Confirmar cadastro`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E8 - Buscar Entidade

### Tabela de Cenário

| Cenários    | Sequência                                     |
|-------------|-----------------------------------------------|
| Cenário 01  | Fluxo Principal                               |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 4.a        |

### Tabela de Decisão

| Decisão               | Cenário 01       | Cenário 02                                         |
|-----------------------|------------------|----------------------------------------------------|
| **Dados da Entidade** | Encontrada       | Não encontrada                                     |
| **Pós-condição**      | Exibe dados da entidade | Erro: entidade não encontrada, solicita nova pesquisa |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que a entidade está cadastrada.
2. **Executar o teste de busca com dados válidos**:
   - Inserir dados da entidade.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema exibe a lista de possíveis entidades.

#### Cenário 02

1. **Buscar** uma entidade inexistente.
2. **Executar o teste de busca**:
   - Inserir dados de uma entidade não cadastrada.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema informa que a entidade não foi encontrada.

---

## CSU | E9 - Atualizar Entidade

### Tabela de Cenário

| Cenários    | Sequência                                         |
|-------------|---------------------------------------------------|
| Cenário 01  | Fluxo Principal                                   |
| Cenário 02  | Fluxo Principal → Fluxo Alternativo 3.a            |
| Cenário 03  | Fluxo Principal → Fluxo Alternativo 6.a            |
| Cenário 04  | Fluxo Principal → Fluxo Alternativo 6.b            |

### Tabela de Decisão

| Decisão               | Cenário 01             | Cenário 02                          | Cenário 03                                     | Cenário 04                                      |
|-----------------------|------------------------|-------------------------------------|------------------------------------------------|-------------------------------------------------|
| **Dados da Entidade** | Localizada e válidos   | Não localizada                      | Inválidos                                      | Faltando                                        |
| **Pós-condição**      | Atualização confirmada | Procura Entidade com outros dados    | Erro: dados inválidos, solicita correção        | Erro: faltando dados, solicita preenchimento obrigatório |

### Roteiro de Teste

#### Cenário 01

1. **Assegurar** que a entidade está cadastrada.
2. **Executar o teste de atualização**:
   - Inserir número de registro da entidade.
   - Inserir novos dados válidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema confirma a atualização.

#### Cenário 02

1. **Assegurar** que a entidade está cadastrada.
2. **Executar o teste de consulta**:
   - Clicar em "`Procurar Entidade`".
   - Inserir informações conhecidas sobre a entidade.
   - Clicar em "`Buscar`".
3. **Verificar** se o sistema retorna uma lista com as possíveis entidades.

#### Cenário 03

1. **Assegurar** que a entidade está cadastrada.
2. **Executar o teste de atualização**:
   - Inserir número de registro da entidade.
   - Inserir dados inválidos.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando correção dos dados.

#### Cenário 04

1. **Assegurar** que a entidade está cadastrada.
2. **Executar o teste de atualização**:
   - Inserir número de registro da entidade.
   - Omitir dados obrigatórios.
   - Clicar em "`Atualizar Dados`".
3. **Verificar** se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## Resumo das CSUs

| CSU | Descrição                |
|-----|--------------------------|
| E1  | Adicionar Aluno          |
| E2  | Buscar Aluno             |
| E3  | Atualizar Aluno          |
| E4  | Adicionar Professor      |
| E5  | Buscar Professor         |
| E6  | Atualizar Professor      |
| E7  | Adicionar Entidade       |
| E8  | Buscar Entidade          |
| E9  | Atualizar Entidade       |

---

Esta especificação detalha os cenários de teste para cada caso de uso (CSU) do sistema, abrangendo fluxos principais e alternativos, decisões baseadas nos dados de entrada e as respectivas pós-condições. Cada CSU inclui um roteiro de teste passo a passo para garantir a correta funcionalidade do sistema em diferentes situações.
