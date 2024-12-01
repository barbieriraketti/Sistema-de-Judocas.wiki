<html>
<body>
<!--StartFragment--><h2>Caso de Uso: E1 - Adicionar Aluno</h2><p><strong>Descrição:</strong> Registra dados do aluno no sistema.</p><h3>Cenários de Teste</h3>
Cenário | Descrição
-- | --
Cenário 1 | Fluxo normal: Secretário preenche os dados corretamente e o aluno é cadastrado com sucesso.
Cenário 2 | Dados obrigatórios ausentes: Secretário tenta confirmar o cadastro sem preencher todos os campos obrigatórios.
Cenário 3 | Dados inválidos fornecidos: Secretário insere dados inválidos e o sistema exibe mensagem de erro.
Cenário 4 | Taxa de filiação não paga: Secretário tenta cadastrar aluno sem a confirmação do pagamento da taxa.

<hr><h3>Roteiro de Teste (Exemplo do <strong>Cenário 1</strong>)</h3><ol><li>Secretário está na tela principal do sistema.</li><li>Seleciona a opção <strong>“Atualizar Entidade”</strong>.</li><li>Sistema exibe a tela de atualização de entidades.</li><li>Secretário insere o número de registro da entidade "E2021001".</li><li>Clica em <strong>“Buscar”</strong>.</li><li>Sistema exibe os dados atuais da entidade.</li><li>Secretário altera o endereço para "Rua D, nº 400".</li><li>Clica em <strong>“Confirmar Alterações”</strong>.</li><li>Sistema salva as alterações e confirma o sucesso da operação.</li></ol><p><strong>Resultado Esperado:</strong> Dados da entidade são atualizados com sucesso no sistema.</p><!--EndFragment-->
</body>
</html>