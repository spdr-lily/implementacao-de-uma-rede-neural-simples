# implementacao-de-uma-rede-neural-simples
* Esse código implementa um modelo de rede neural para classificar as espécies de flores do conjunto de dados Iris, um clássico em aprendizado de máquina.
* As bibliotecas necessárias são importadas, incluindo TensorFlow, Keras e Scikit-learn.
* O conjunto de dados Iris é carregado, contendo quatro características por amostra (como comprimento e largura das sépalas e pétalas) e três possíveis classes de flores.
* A variável X armazena as características, enquanto y armazena os rótulos das classes, que são posteriormente transformados em um formato one-hot encoded para serem usados na função de perda categórica durante o treinamento.
* Em seguida, os dados são divididos em conjuntos de treino, validação e teste.
  * O conjunto de treino é usado para ajustar os parâmetros da rede, o conjunto de validação serve para monitorar o desempenho do modelo durante o treinamento, e o conjunto de teste é usado para avaliar a generalização do modelo final.
* O modelo de rede neural é definido com três camadas densas: a primeira camada tem 64 neurônios, a segunda 32 neurônios, ambas usando a função de ativação ReLU, e a camada de saída possui 3 neurônios, correspondendo às três classes do conjunto de dados, com a função de ativação softmax.
* O modelo é compilado utilizando o otimizador Adam e a função de perda categórica, adequada para classificação multiclasse.
* O modelo será treinado por 10 épocas, ou seja, ele vai passar 10 vezes por todo o conjunto de dados de treinamento.
* Os dados serão divididos em lotes de 8 amostras. Isso significa que o modelo atualiza seus pesos após cada lote de 8 exemplos.
* Durante o treinamento, o modelo também será avaliado com os dados de validação. Isso ajuda a monitorar o desempenho em dados que ele não está usando para aprender diretamente.
* O desempenho final do modelo é avaliado no conjunto de teste, e a precisão é exibida, indicando a eficácia do modelo na classificação correta das espécies de flores.
