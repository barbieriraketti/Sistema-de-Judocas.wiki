# Documento de Casos de Uso - Sistema de Gestão de Judô

## Versão: 1.0
**Data:** 05/12/2009  
**Preparado por:** Aécio Santos e Wandreson Araújo  
**Preparado para:** Federação Piauiense de Judô  

---

## Histórico de Revisões
| **Data**       | **Versão** | **Autor**         | **Descrição** |
|-----------------|------------|-------------------|---------------|
|                 |            |                   |               |

---

## Revisões do Documento
| **Data**       | **Versão** | **Nome da Revisão** | **Informações de Contato** |
|-----------------|------------|---------------------|----------------------------|
|                 |            |                     |                            |

---

## Aprovação do Documento
| **Data**       | **Versão** | **Nome**            | **Informações de Contato** |
|-----------------|------------|---------------------|----------------------------|
|                 |            |                     |                            |

---

# Casos de Uso do Sistema de Gestão

## Formulário de Casos de Uso

| **Caso de Uso**          | **E1 - Adicionar Aluno**                                                                                  |
|--------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**            | Registra dados do aluno no sistema                                                                      |
| **Atores**               | **Primário:** Secretário<br>**Secundário:** Aluno, Professor                                            |
| **Prioridade**           | Alta                                                                                                    |
| **Risco**                | Baixo                                                                                                   |
| **Pre-condições**        | 1. O secretário está com o sistema iniciado na tela principal.<br>2. A taxa de filiação já foi paga.     |
| **Trigger**              | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação                              |
| **Fluxo de Eventos**     | 1. O Aluno ou Professor solicita filiação de um aluno.<br>2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema.<br>3. O Sistema exibe a tela de cadastro de alunos.<br>4. O Aluno ou Professor fornece os dados do aluno.<br>5. O Secretário insere os dados no sistema.<br>6. O Secretário seleciona a opção “Confirmar Cadastro”.<br>7. O Sistema confirma a filiação e fornece o número de filiado. |
| **Fluxo Alternativo**    | **6.a Dados inválidos foram fornecidos:**<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>**6.b Dados obrigatórios não foram fornecidos:**<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**        | 1. O Sistema emite carteira de filiado                                                                  |
| **Requisitos não-funcionais relacionados** | E1-1. Usabilidade<br>E1-2. Confiabilidade                                                                |


| **Caso de Uso**          | **E2 - Consultar Aluno**                                                                                 |
|--------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**            | Consulta informações do aluno no sistema                                                                |
| **Atores**               | **Primário:** Secretário                                                                                |
| **Prioridade**           | Média                                                                                                   |
| **Risco**                | Baixo                                                                                                   |
| **Pre-condições**        | O secretário está com o sistema iniciado na tela principal.                                             |
| **Trigger**              | O Secretário deseja verificar as informações de um aluno.                                               |
| **Fluxo de Eventos**     | 1. O Secretário seleciona a opção “Consultar Aluno”.<br>2. O Sistema exibe a tela de consulta.<br>3. O Secretário insere o nome ou o número de filiação do aluno.<br>4. O Sistema busca e exibe as informações do aluno. |
| **Fluxo Alternativo**    | **4.a Aluno não encontrado:**<br>4.a.1 O Sistema informa que o aluno não foi encontrado.<br>4.a.2 Retorna ao passo 3. |
| **Pós-condições**        | Nenhuma                                                                                                 |
| **Requisitos não-funcionais relacionados** | E2-1. Usabilidade                                                                              |


| **Caso de Uso**          | **E3 - Atualizar Dados do Aluno**                                                                        |
|--------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**            | Atualiza as informações de um aluno no sistema                                                          |
| **Atores**               | **Primário:** Secretário                                                                                |
| **Prioridade**           | Alta                                                                                                    |
| **Risco**                | Médio                                                                                                   |
| **Pre-condições**        | O secretário está com o sistema iniciado na tela principal.                                             |
| **Trigger**              | O Secretário precisa alterar os dados de um aluno.                                                     |
| **Fluxo de Eventos**     | 1. O Secretário seleciona a opção “Atualizar Aluno”.<br>2. O Sistema exibe a tela de consulta.<br>3. O Secretário localiza o aluno.<br>4. O Sistema exibe os dados do aluno.<br>5. O Secretário altera os dados necessários.<br>6. O Secretário confirma a alteração.<br>7. O Sistema salva as alterações. |
| **Fluxo Alternativo**    | **5.a Dados inválidos fornecidos:**<br>5.a.1 O Sistema informa que os dados fornecidos são inválidos.<br>5.a.2 Retorna ao passo 5. |
| **Pós-condições**        | Os dados do aluno são atualizados no sistema.                                                           |
| **Requisitos não-funcionais relacionados** | E3-1. Usabilidade<br>E3-2. Confiabilidade                                                                |



| **Caso de Uso**          | **E4 - Excluir Aluno**                                                                                   |
|--------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**            | Remove um aluno do sistema                                                                              |
| **Atores**               | **Primário:** Secretário                                                                                |
| **Prioridade**           | Alta                                                                                                    |
| **Risco**                | Médio                                                                                                   |
| **Pre-condições**        | O secretário está com o sistema iniciado na tela principal.                                             |
| **Trigger**              | O Secretário decide excluir o registro de um aluno.                                                    |
| **Fluxo de Eventos**     | 1. O Secretário seleciona a opção “Excluir Aluno”.<br>2. O Sistema exibe a tela de consulta.<br>3. O Secretário localiza o aluno.<br>4. O Sistema exibe os dados do aluno.<br>5. O Secretário confirma a exclusão.<br>6. O Sistema remove o aluno do sistema. |
| **Fluxo Alternativo**    | **5.a Operação cancelada:**<br>5.a.1 O Secretário cancela a exclusão.<br>5.a.2 O Sistema não realiza nenhuma alteração. |
| **Pós-condições**        | O aluno é removido do sistema.                                                                          |
| **Requisitos não-funcionais relacionados** | E4-1. Confiabilidade                                                                               |


| **Caso de Uso**          | **E5 - Emitir Carteira de Filiado**                                                                      |
|--------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**            | Emite a carteira de filiado do aluno.                                                                  |
| **Atores**               | **Primário:** Secretário                                                                                |
| **Prioridade**           | Alta                                                                                                    |
| **Risco**                | Baixo                                                                                                   |
| **Pre-condições**        | 1. O aluno já está cadastrado.<br>2. Os dados do aluno estão corretos no sistema.                       |
| **Trigger**              | O Secretário solicita a emissão da carteira de filiado.                                                |
| **Fluxo de Eventos**     | 1. O Secretário seleciona a opção “Emitir Carteira”.<br>2. O Sistema gera a carteira com os dados do aluno.<br>3. O Sistema exibe a prévia da carteira.<br>4. O Secretário confirma a emissão.<br>5. O Sistema emite a carteira. |
| **Fluxo Alternativo**    | **3.a Dados incorretos:**<br>3.a.1 O Sistema informa que há dados incorretos.<br>3.a.2 Retorna ao cadastro para correção. |
| **Pós-condições**        | A carteira de filiado é emitida.                                                                       |
| **Requisitos não-funcionais relacionados** | E5-1. Usabilidade                                                                               |


### **E6 - Atualizar Professor**

| **Campo**                  | **Descrição**                                          |
|----------------------------|--------------------------------------------------------|
| **Caso de Uso**             | E6 - Atualizar Professor                               |
| **Descrição**               | Atualiza os dados pessoais de um professor previamente cadastrado no sistema |
| **Atores**                  | Primário: Secretário, Secundário: Professor            |
| **Prioridade**              | Alta                                                   |
| **Risco**                   | Baixo                                                  |
| **Pré-condições**           | 1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para localizá-lo; 2. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**                 | Mudanças nos dados pessoais do Professor notificadas ao Secretário |
| **Fluxo de Eventos**        | 1. Secretário seleciona a opção “Atualizar Professor”; 2. O Sistema exibe a tela de atualização de professores; 3. Secretário fornece o número de registro do Professor; 4. Sistema exibe os dados do Professor; 5. Secretário fornece os novos dados do Professor; 6. Secretário seleciona “Atualizar Dados”; 7. Sistema confirma a atualização. |
| **Fluxo Alternativo**       | 3.a. Secretário não sabe o número de registro: 3.a.1 Selecione “Procurar Professor”; 3.a.2 Sistema exibe a tela de busca de professores; 3.a.3 Secretário fornece os dados conhecidos sobre o professor; 3.a.4 Sistema retorna lista de possíveis professores; 3.a.5 Secretário escolhe o Professor. <br> 6.a Dados inválidos: 6.a.1 Sistema informa erro e solicita correções. <br> 6.b Dados obrigatórios não fornecidos: 6.b.1 Sistema solicita os dados obrigatórios. |
| **Pós-condições**           | Dados do professor atualizados no sistema.            |
| **Requisitos não-funcionais** | E1-1. Usabilidade, E1-2. Confiabilidade                |

---

### **E7 - Adicionar Entidade**

| **Campo**                  | **Descrição**                                          |
|----------------------------|--------------------------------------------------------|
| **Caso de Uso**             | E7 - Adicionar Entidade                                |
| **Descrição**               | Registra uma Entidade no sistema                       |
| **Atores**                  | Primário: Secretário                                   |
| **Prioridade**              | Alta                                                   |
| **Risco**                   | Baixo                                                  |
| **Pré-condições**           | 1. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**                 | Uma nova entidade oferece prática de Judô             |
| **Fluxo de Eventos**        | 1. Professor fornece dados sobre a nova entidade; 2. Secretário seleciona “Cadastrar Entidade”; 3. Sistema exibe a tela de cadastro de entidades; 4. Secretário insere os dados da Entidade; 5. Secretário confirma o cadastro; 6. Sistema confirma o cadastro da Entidade. |
| **Fluxo Alternativo**       | 5.a Dados inválidos: 5.a.1 Sistema solicita correções; 5.b Dados obrigatórios não fornecidos: 5.b.1 Sistema solicita os dados obrigatórios. |
| **Pós-condições**           | Entidade cadastrada no sistema.                        |
| **Requisitos não-funcionais** | E1-1. Usabilidade, E1-2. Confiabilidade                |

---

### **E8 - Buscar Entidade**

| **Campo**                  | **Descrição**                                          |
|----------------------------|--------------------------------------------------------|
| **Caso de Uso**             | E8 - Buscar Entidade                                   |
| **Descrição**               | Pesquisa por entidades cadastradas no sistema         |
| **Atores**                  | Primário: Secretário                                   |
| **Prioridade**              | Alta                                                   |
| **Risco**                   | Baixo                                                  |
| **Pré-condições**           | 1. Já existem entidades cadastradas no sistema. 2. Secretário conhece alguns dados sobre a entidade a ser buscada. |
| **Trigger**                 | Secretário necessita de dados de uma entidade.        |
| **Fluxo de Eventos**        | 1. Secretário seleciona “Pesquisar Entidades”; 2. Sistema exibe a tela de busca; 3. Secretário fornece dados da entidade; 4. Secretário confirma a busca; 5. Sistema retorna uma lista de entidades encontradas. |
| **Fluxo Alternativo**       | 4.a Sistema não encontra nenhuma entidade: 4.a.1 Sistema informa que a entidade não foi encontrada. |
| **Pós-condições**           | Dados da entidade localizados no sistema.             |
| **Requisitos não-funcionais** | E1-1. Performance                                      |

---

### **E9 - Atualizar Entidade**

| **Campo**                  | **Descrição**                                          |
|----------------------------|--------------------------------------------------------|
| **Caso de Uso**             | E9 - Atualizar Entidade                                |
| **Descrição**               | Atualiza os dados de uma Entidade previamente cadastrada no sistema |
| **Atores**                  | Primário: Secretário                                   |
| **Prioridade**              | Alta                                                   |
| **Risco**                   | Baixo                                                  |
| **Pré-condições**           | 1. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**                 | Mudanças nos dados da Entidade são notificadas ao Secretário |
| **Fluxo de Eventos**        | 1. Secretário seleciona “Atualizar Entidade”; 2. Sistema exibe a tela de atualização de entidades; 3. Secretário fornece número de registro da Entidade; 4. Sistema exibe os dados da Entidade; 5. Secretário fornece os novos dados; 6. Secretário confirma atualização; 7. Sistema confirma a atualização. |
| **Fluxo Alternativo**       | 3.a Secretário não sabe o número de registro: 3.a.1 Selecione “Procurar Entidade”; 3.a.2 Sistema exibe a tela de busca de entidades; 3.a.3 Secretário fornece os dados conhecidos; 3.a.4 Sistema retorna lista de possíveis entidades; 3.a.5 Secretário escolhe a Entidade. <br> 6.a Dados inválidos: 6.a.1 Sistema informa erro e solicita correções. <br> 6.b Dados obrigatórios não fornecidos: 6.b.1 Sistema solicita os dados obrigatórios. |
| **Pós-condições**           | Dados da entidade atualizados no sistema.             |
| **Requisitos não-funcionais** | E1-1. Usabilidade, E1-2. Integridade de Dados         |

