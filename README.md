# Poder-de-Mercado
## Análise de Poder de Mercado, uma brincadeira

Gostaria de entender se os preços de determinado mercado seriam compatíveis com preços de mercado ou se existe algum poder de mercado (grau de monopólio) embutido naquela indústria.

Para isso quero construir um projeto do zero. O projeto empírico que considero viável (por simplicidade) consiste em utilizar os preços de um mercado para estimar o mark-up embutido. Para estimar o mark-up devo lembrar que ele é o inverso da elascidade (1/|e|). 

Para achar a elasticidade preço da demanda por um produto, de forma simplista, podemos calcular a regressão que leva um preço a determinada quantidade:

*ln⁡(Q)= α+β*ln(P)+ ε*
	
Onde β é a elasticidade-preço da demanda pelo bem e é nossa variável chave pois a partir dela vamos para o índice de Lerner (como visto em microeconomia intermediária - obrigado Varian).

*(P-Cmg)/P= -1/(|e|)*

## Qual a elasticidade-preço implícita no mercado de boi gordo?

O primeiro desafio é encontrar os dados relativos ao Preço do Boi-Gordo. No Cepea temos os preços por estado e por arroba, vou fazer isso.
