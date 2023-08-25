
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
