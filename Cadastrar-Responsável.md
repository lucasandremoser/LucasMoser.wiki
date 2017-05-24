 ### DESCRIÇÃO 
Efetuar Cadastro do Responsável no Sistema

### ATORES
1. Secretaria 

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-aluno)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastrar Responsável".
2. Sistema mostra consulta dos Responsáveis.
3. Usuário clica no botão "Cadastrar".
4. Sistema abre a tela de cadastro conforme protótipo.
5. Preenche as informações.
6. Usuário clica no botão "Salvar".
7. Sistema valida RN (Regras de Negocio).
8. Sistema exibe mensagem "Responsável Salvo com sucesso"

### FLUXOS ALTERNATIVOS
Alternativa ao passo 7.
1. Usuário não preenche responsável 
2. Sistema Valida RN1
3. Sistema exibe a mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**Responsável**
1. Nome
2. Aluno pelo qual é responsável
3. Endereço
4. Telefone

### REGRAS-DE-NEGOCIO
1. Validar o preenchimento do campo de cadastramento