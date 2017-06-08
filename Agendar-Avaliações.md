### DESCRIÇÃO 
Efetuar o Agendamento de Avaliações.

### ATORES
1. Professor
2. Coordenador
3. Secretaria

### PRÉ-CONDIÇÕES

1. [Cadastro de Turma](cadastro-turma)
2. [Cadastro de Disciplina](cadastro-disciplina)

### FLUXO-PRINCIPAL
1. Usuário acessa a tela de agendamento das avaliações.
2. Sistema exibe a listagem avaliações.
3. Usuário seleciona "Disciplina e Turma".
4. Sistema exibe listagem de dia e horários disponíveis para avaliação.
5. Usuário seleciona "Agendar Data".
6. Usuário preenche campo de agendamento das avaliações.
7. Sistema validar RN1 - Valida dia e horário solicitado para agendamento.
8. Sistema validar RN2 - Valida preenchimento dos campos obrigatórios.
8. Usuário seleciona opção "Finalizar".
9. Sistema atualiza listagem de agendamento.

### FLUXOS ALTERNATIVOS
Alternativa ao passo 7 - {Validação da RN1}
1. Usuário escolhe dia e/ou horário que não tem avaliação.
2. Sistema exibe mensagem "Dia e/ou Horário não constam avaliações marcadas".
3. Sistema não autoriza o agendamento da avaliação.

Alternativa ao passo 8 - {Validação da RN2}
1. Usuário não preencheu os campos obrigatórios
2. Sistema exibe mensagem "Preencha os campos obrigatórios (*)"
3. Sistema não autoriza o agendamento da avaliação

### ESTRUTURA DE DADOS
**(Agendar avaliações)**

1. Aluno
2. Turma
3. Disciplina
4. Data
5. Assunto da Avaliação.

### REGRAS DE NEGOCIO
1. RN1 - Valida dia e horário solicitado para agendamento.
2. RN2 - Valida preenchimento dos campos obrigatórios.