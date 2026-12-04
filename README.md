Rota Inteligente: Otimização de Entregas com Algoritmos de IA

 Sobre o projeto

O Rota Inteligente é um projeto acadêmico desenvolvido em Python com o objetivo de demonstrar como técnicas de Inteligência Artificial e algoritmos de busca podem auxiliar no planejamento e na organização de entregas da empresa fictícia Sabor Express.

O projeto utiliza um mapa em formato de grade para representar uma rede simplificada de ruas, distribuir pedidos em grupos e calcular caminhos entre os locais de entrega.
 Objetivos

- Representar uma rede de ruas utilizando grafos.
- Encontrar caminhos com o algoritmo A*.
- Agrupar pedidos utilizando K-Means.
- Organizar a sequência de entregas com a estratégia de vizinho mais próximo.
- Calcular e analisar as distâncias percorridas.

 Tecnologias utilizadas

- Python
- Google Colab
- NetworkX
- Matplotlib
- Pandas
- NumPy
- Scikit-learn

 Algoritmos utilizados

A*: utilizado para encontrar caminhos entre dois pontos do mapa.

K-Means: utilizado para dividir os oito pedidos em dois grupos, considerando suas coordenadas.

Vizinho mais próximo:** utilizado para organizar a sequência de atendimento dos pedidos em cada grupo.

 Resultados obtidos

A simulação foi realizada com oito pedidos distribuídos em dois grupos.

| Indicador | Grupo 0 | Grupo 1 |
|---|---:|---:|
| Quantidade de entregas | 5 | 3 |
| Distância percorrida | 17 unidades | 10 unidades |
| Média por entrega | 3,40 unidades | 3,33 unidades |

Distância total: 27 unidades.

As distâncias são abstratas e representam os deslocamentos no mapa simulado, não quilômetros reais.
![Gráfico de distâncias](grafico_distancias.png)

 Visualização das rotas
 ![Mapa das rotas](mapa_rotas_entregas.png)

O projeto apresenta um mapa esquemático em grade para representar os pontos e caminhos utilizados na simulação.

 Arquivos do projeto

Rota_Inteligente_Colab.ipynb` — notebook com o código Python.
resultados_rota_inteligente.csv` — tabela com os resultados.
Documentacao_Rota_Inteligente.pdf` — documentação do projeto.
mapa_rotas_entregas.png` — imagem do mapa das rotas.
grafico_distancias.png` — gráfico comparativo das distâncias.

 Como executar

1. Abra o notebook no Google Colab.
2. Execute as células na ordem apresentada.
3. Confira as visualizações, os agrupamentos e os resultados.

 Limitações

O projeto utiliza dados fictícios e distâncias abstratas. Não considera trânsito real, velocidade dos veículos, tempo de entrega ou custos operacionais.

O K-Means realiza agrupamentos com base nas coordenadas, e a estratégia de vizinho mais próximo é uma heurística que não garante a menor distância total possível.

 Melhorias futuras

- Utilizar dados reais de localização.
- Considerar condições de trânsito.
- Incluir tempo e custo das entregas.
- Testar outros algoritmos de otimização.
- Comparar diferentes estratégias de planejamento de rotas.

 Finalidade acadêmica

Projeto desenvolvido para FACULDADE DE ENGENHARIA DA COMPUTAÇAO UNIFECAF.
