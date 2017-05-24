### DESCRIÇÃO
Efetuar Cadastro de Disciplina no Sistema.

### ATORES
1. Secretaria.

### PRÉ-CONDIÇÕES
1. Ter executado [Cadastrar Professor](Cadastrar-Professor)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Disciplina".
2. Sistema mostra consulta de disciplina.
3. Usuário clica no botão "Cadastrar".
4. Sistema abre a tela de cadastro conforme protótipo.
5. Preenche a informação.
6. Usuário clica no botão "Salvar".
7. Sistema Validar RN (Regra de Negocio).
8. Sistema exibe a mensagem "Disciplina salva com sucesso"

### FLUXO ALTERNATIVO
**Alternativa ao passo 7**
1. Usuário não preenche disciplina
2. Sistema valida RN1
3. Sistema exibe a mensagem "Disciplina Inexistente"

### ESTRUTURA DE DADOS
**Disciplina**
1. Professor
2. Nome Disciplina

### REGRA DE NEGOCIO
1. Validar a disciplina.