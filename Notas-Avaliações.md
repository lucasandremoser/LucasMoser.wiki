### DESCRIÇÃO
Digitalizar Notas de Avaliações dos Alunos.

### ATORES
1. Professor
2. Coordenador

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Turma](Cadastrar-Turma)
2. Ter Executado [Cadastrar Disciplina](Cadastrar-Disciplina)
3. Ter Executado [Cadastrar Aluno](Cadastrar-Aluno)

### FLUXO PRINCIPAL
1. Usuário acessa a tela de notas de avaliações.
2. Sistema exibe a listagem disciplina.
3. Usuário seleciona "Disciplina e Turma".
4. Sistema abre campo de "Notas de Avaliações".
5. Usuário seleciona "Inserir Nota".
6. Sistema exibe planilha de notas.
7. Sistema exibe aluno na turma selecionada.
8. Usuário preenche os campos das notas.
9. Sistema validar RN1 -  Validar Notas
10. Usuário seleciona opção "Finalizar"
11. Sistema atualiza listagem de notas das avaliações dos alunos

### FLUXO ALTERNATIVO
**Alternativa ao passo 9 - {Validação da RN1}**

1. Usuário deixa de preencher e/ou excede valor no campo de notas.
2. Sistema exibe mensagem "Preencha o campo de notas corretamente".
3. Sistema não atualiza as notas.

### ESTRUTURA DE DADOS
**Notas Avaliações**

1. Aluno
2. Turma
3. Disciplina
4. Notas

### REGRA DE NEGOCIO
1. Validar notas (Valor Minimo - (0), Valor Maximo - (10))