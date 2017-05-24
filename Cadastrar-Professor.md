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
1. Usuário não preenche os campos de cadastramento obrigatório 
2. Sistema valida RN1.
3. Sistema exibe a mensagem " Preencha os campos obrigatórios (*)"

### ESTRUTURA DE DADOS
**Professor**
1. Nome
2. Sexo
3. Idade
4. RG
5. CPF
6. Endereço
7. Estado Civil
8. Graduação
9. Telefones para contato
10. Email
11. Disciplina
12. Turma

### REGRA DE NEGOCIO
1. Validar o preenchimento do campos de cadastramento(Tamanho Minimo, selecionar Opções).