### DESCRIÇÃO
Efetuar Transferência de Alunos.

### ATORES

1. Secretaria
2. Coordenador

### PRÉ-CONDIÇÕES

1. Ter Executado [Cadastrar Curso](Cadastrar-Curso)
2. Ter Executado [Cadastrar Turma](Cadastrar-Turma)
3. Ter Executado [Cadastrar Aluno](Cadastrar-Aluno)
4. Ter Executado [Cadastrar Responsável](Cadastrar-Responsável)

### FLUXO PRINCIPAL

1. Usuário acessa a tela de transferência.
2. Sistema exibe a listagem de turmas do ano letivo atual.
3. Usuário seleciona "Transferir de Turma".
4. Sistema exibe listagem de todas as turmas.
5. Usuário seleciona "Transferir Aluno".
6. Sistema mostra se o aluno esta apto a ser transferido.
7. Usuário seleciona Turma.
8. Usuário clica no botão "Transferir".
9. Sistema valida regra RN1 - Não permitir transferência de aluno em ano letivo diferente.
10. Sistema valida regra RN2 - Não permitir transferência de aluno com pendência financeira.
11. Sistema atualiza listagem de alunos na turma.
12. Usuário seleciona opção "Finalizar"
13. Sistema atualiza listagem de turmas com contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9 - {Validação da RN1}**

1. Usuário seleciona turma com ano letivo diferente do aluno
2. Sistema exibe mensagem "Aluno não está no mesmo ano letivo"
3. Sistema não efetua transferência

**Alternativa ao passo 10 - {Validação da RN2}**

1. Usuário seleciona aluno com pendencia financeira na instituição.
2. Sistema exibe mensagem "Aluno Esta em Pendencia Financeira"
3. Sistema não efetua transferência

### ESTRUTURA DE DADOS
**Transferir**

1. Aluno
2. Turma

### REGRA DE NEGOCIO
1. RN1 - Não permitir transferência de aluno em ano letivo diferente.
2. RN2 - Não permitir transferência de aluno com pendência financeira.