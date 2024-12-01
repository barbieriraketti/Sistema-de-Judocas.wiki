# Especificação de Teste de Sistema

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
