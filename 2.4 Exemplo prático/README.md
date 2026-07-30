# 2.4 Exemplo pratico
* Autor: Hugo Gomes
* [Github]()

**Descrição**
Exemplo simples do processo de treinamento de uma RNA do tipo Perceptron de camada simples

# Dados de entrada
| Entrada 1 da RNA | Entrada 2 da RNA | Saída da RNA |
|------------------|------------------|--------------|
| P                | Q                | PvQ          |
| 1                | 1                | 1            |
| 1                | 0                | 1            |
| 0                | 1                | 1            |
| 0                | 0                | 0            |

# Modelo de saida
| x1	|  x2 |	 t | v1  	| v2 	| v0 |	 yin |	 y |	 Estado 	| v1(novo) 	| v2(novo) 	| v0(novo) |
|------------------|------------------|------------------|------------------| ------------------|------------------|------------------|------------------|	 ------------------|------------------|------------------|------------------|
|1	|1|	1	|0,3|	-0,2|	0,4|	0,5|	1|	acertou|	0,3|	-0,2|	0,4|