
# Tarefas

* Definição de arquitetura
* Elaboração da modelagem de dados
* Criação dos requisitos funcionais no backend

# Arquitetura 

Será adotada a arquitetura em três camadas.
A motivação para esta decisão se dá pelo fato de a complexidade da demanda abordada e o escopo neste projeto ser pequena, logo, não há necessidade de uma arquitetura mais complexa.

# Modelagem de dados

Descrição da tarefa abordada:

_Surgiu uma nova demanda urgente e precisamos de uma área exclusiva para fazer o upload de um arquivo das transações feitas na venda de produtos por nossos clientes. Nossa plataforma trabalha no modelo criador-afiliado, sendo assim um criador pode vender seus produtos e ter 1 ou mais afiliados também vendendo esses produtos, desde que seja paga uma comissão por venda._

* A caracterização do vínculo entre o criador e o afiliado é tida pelo produto e pelo vendedor aonde neste contexto, um produto está associado a vários vendedores.
* Será criada uma tabela para produtos, vendedores, e tipos de transações para fins de normalização dos dados.
* O conteúdo do arquivo será gravado em uma tabela de transações.

# Diário de desenvolvimento

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Data | Contexto | Motivação | Justificativa
-- | -- | -- | --
25/08/2023 | Arquitetura | Qual será o padrão de arquitetura do projeto? | Utilizaremos o padrão de arquitetura Three-Tier (Três camadas) devido a complexidade e escopo de demanda baixos.
25/08/2023 | Requisito não funcional | Qual será o banco de dados utilizado no sistema? | Utilizaremos o MySQL pelo fato dele ser gratuito e porque eu quero utilizar.
25/08/2023 | Requisito não funcional | Como a aplicação será executada? | Será utilizado o docker para prover toda a estrutura não funcional e o docker compose para a orquestração.
25/08/2023 | Requisito não funcional | A aplicação trabalhará com autenticação? | Sim, Será utilizado o token JWT e para isso utilizaremos o AspNetIdentity para gerenciar a criação e validação do token nos endpoints.
25/08/2023 | Requisito não funcional | Haverá algum log para as atividades do sistema? | Sim. utilizaremos o Serilog para capturar os logs e exibí-los em um console
25/08/2023 | Backend | O projeto trabalhará com exceptions para listar erros esperados? | Não. Vamos adotar a proposta de design by contracts, ou seja, tratarei exceptions de fato como exceptions (não se espera que o banco de dados caia!) e os erros de validação serão tratados como possíveis erros logo será validado a existência deles.

<!--EndFragment-->
</body>
</html>