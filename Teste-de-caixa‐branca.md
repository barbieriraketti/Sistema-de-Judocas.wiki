# Testes Unitários

## Classe `AlunoTest`

- **`testFiliado`**
  Verifica se o `Filiado` associado ao `Aluno` é configurado corretamente, incluindo o nome e o CPF.
 ```java
 @Test
    public void testFiliado() {
        filiado.setNome("nome do filiado");
        filiado.setCpf("123456");

        aluno.setFiliado(filiado);
        assertEquals(filiado, aluno.getFiliado());
        assertEquals("nome do filiado", aluno.getFiliado().getNome());
        assertEquals("123456", aluno.getFiliado().getCpf());
    }
```

- **`testProfessor`**  
  Confirma se o `Professor` associado ao `Aluno` é configurado corretamente, incluindo os dados do `Filiado` do professor.
 ```java
@Test
    public void testProfessor() {
        filiadoProf.setNome("nome do professor");
        professor.setFiliado(filiadoProf);

        aluno.setProfessor(professor);
        assertEquals(professor, aluno.getProfessor());
        assertEquals("nome do professor", aluno.getProfessor().getFiliado().getNome());
    }
```

- **`testEntidade`**  
  Valida se a `Entidade` associada ao `Aluno` é configurada corretamente, garantindo que o nome da entidade é atribuído e recuperado corretamente.
 ```java
 @Test
    public void testEntidade() {
        entidade.setNome("nome da entidade");
        aluno.setEntidade(entidade);
        assertEquals(entidade, aluno.getEntidade());
        assertEquals("nome da entidade", aluno.getEntidade().getNome());
    }
```

---

## Classe `EntidadeTest`

- **`testEntidade`**  
  Verifica se os atributos de uma `Entidade` (nome e CNPJ) são configurados e recuperados corretamente.
 ```java
 @Test
    public void testEntidade() {
        entidade.setNome("nome da entidade");        
        entidade.setCnpj("123456");
        assertEquals("123456", entidade.getCnpj());
        assertEquals("nome da entidade", entidade.getNome());
    }
```

- **`testEndereco`**  
  Testa se um `Endereco` associado a uma `Entidade` é configurado corretamente e se os dados do endereço são recuperados adequadamente.
 ```java
 @Test
    public void testEndereco() {
        endereco.setRua("Avenida Paulista");
        endereco.setNumero("6666");
        endereco.setCidade("SP");
        endereco.setEstado("SP");
        entidade.setEndereco(endereco);
        assertEquals(endereco, entidade.getEndereco());
    }
```

---

## Classe `FaixaTest`

- **`testCor`**  
  Valida se a cor da faixa é configurada corretamente.
 ```java
 @Test
    public void testCor() {        
        cor = CorFaixa.VERDE;
        faixa.setCor(cor);
        assertEquals(cor, faixa.getCor());
    }
```

- **`testFaixaAluno`**  
  Confirma se uma lista de faixas pode ser associada ao `Filiado` de um `Aluno` e se os valores são recuperados corretamente.
 ```java
 @Test
    public void testFaixaAluno() {
        cor = CorFaixa.VERDE;
        
        filiado.setNome("nome do filiado");
        
        
        faixa.setCor(cor);
        faixas.add(faixa);
        filiado.setFaixas(faixas);

        aluno.setFiliado(filiado);
        
        assertEquals(faixas, aluno.getFiliado().getFaixas());
    }
```