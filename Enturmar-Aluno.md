### DESCRIÇÃO
Efetuar Enturmação de Alunos em Turmas Disponíveis

### ATORES

1. Secretaria
2. Coordenador

### PRÉ-CONDIÇÕES

1. Ter Executado [Cadastrar Aluno](Cadastrar-Aluno)
2. Ter Executado [Cadastrar Turma](Cadastrar-Turma)
3. Ter Executado [Cadastrar Responsável](Cadastrar-Responsável)

### FLUXO PRINCIPAL

1. Usuário acessa a tela de enturmação.
2. Sistema exibe a listagem de turmas do ano letivo atual.
3. Usuário seleciona "Turma".
4. Sistema exibe alunos já enturmados na turma selecionada.
5. Usuário seleciona "Pesquisa de Alunos".
6. Sistema mostra os alunos aptos a fazer parte da turma.
7. Usuário seleciona aluno(s) a serem enturmados.
8. Usuário clica no botão "Enturmar"
9. Sistema valida regra RN1 - Validar número máximo de alunos por turma.
10. Sistema valida regra RN2 - Não permitir enturmação de aluno com pendência na biblioteca.
11. Sistema valida regra RN3 - Não permitir enturmação de aluno com pendência financeira.
12. Sistema atualiza listagem de alunos na turma.
13. Usuário seleciona opção "Finalizar"
14. Sistema atualiza listagem de turmas com contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9 - {Validação da RN1}**

1. Usuário seleciona mais alunos do que permitido no cadastro da turma
2. Sistema exibe mensagem "Turma Acima do Limite"
3. Sistema não efetua enturmação

**Alternativa ao passo 10 - {Validação da RN2}**

1. Usuário seleciona aluno com pendencia financeira na biblioteca
2. Sistema exibe mensagem "Aluno Esta em Pendencia Financeira na Biblioteca"
3. Sistema não efetua enturmação

**Alternativa ao passo 11 - {Validação da RN3}**

1. Usuário seleciona aluno com pendencia financeira na instituição.
2. Sistema exibe mensagem "Aluno Esta em Pendencia Financeira"
3. Sistema não efetua enturmação

### ESTRUTURA DE DADOS
**Enturmação**

1. Aluno
2. Turma
3. Data e Hora
4. Usuário

### REGRA DE NEGOCIO
1. RN1 - Validar número máximo de alunos por turma.
2. RN2 - Não permitir enturmação de aluno com pendência na biblioteca.
3. RN3 - Não permitir enturmação de aluno com pendência financeira.