### DESCRIÇÃO
Efetuar Cadastro de Curso no Sistema.

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Aluno](Cadastrar-Aluno)

### FLUXO PRINCIPAL
1.  Acessar o link "Cadastrar Curso".
2. Sistema mostra consulta de Cursos.
3. Usuário preenche a informação.
4. Usuário clica no botão "Salvar".
5. Sistema Validar RN (Regra de Negocio).
6. Sistema exibe a mensagem "Curso salvo com sucesso"

### FLUXO ALTERNATIVO
**Alternativa ao passo 5**
1. Usuário preenche curso
2. Sistema valida RN1
3. Sistema exibe a mensagem "Curso Inexistente"

### ESTRUTURA DE DADOS
**Curso**
1. Nome
2. Email
3. Sexo
4. Idade
5. Endereço

### REGRA DE NEGOCIO
1. Validar o curso.