### DESCRIÇÃO
Efetuar Cadastro de Professor no Sistema.

### ATORES
1. Secretaria

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Professor".
2. Sistema abre a tela de cadastro conforme protótipo.
3. Preenche informações nos campos solicitados.
4. Usuário clica no botão "Salvar".
5. Sistema Validar RN (Regra de Negocio).
6. Sistema exibe a mensagem "Professor Cadastrado".

### FLUXO ALTERNATIVO
**Alternativa ao passo 5**
1. Usuário preenche os campos de cadastramento obrigatório 
2. Sistema valida RN1.
3. Sistema exibe a mensagem " Preencha os campos obrigatórios (*)"

### ESTRUTURA DE DADOS
**Professor**
1. Nome
2. Sexo
3. Idade
4. RG
5. Endereço
6. Estado Civil
7. Graduação
8. Telefones para contato
9. Email
10. Disciplina
11. Turma

### REGRA DE NEGOCIO
1. Validar o preenchimento do campo de cadastramento(Tamanho Minimo, selecionar Opções).