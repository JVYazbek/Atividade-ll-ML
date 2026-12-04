# Continuação da Atividade II

O notebook `atividade_ii_classificacao.ipynb` contém a leitura da base, a preparação comum dos dados, a divisão estratificada em treino e teste, a regressão logística e a busca/avaliação de SVM linear e RBF. A implementação ainda está parcial; complete os itens abaixo antes de entregar.

## 1. Conferir as decisões da Atividade I

1. Confirmar qual foi a métrica principal definida na Atividade I. Se não foi average precision, alterar `METRICA_PRINCIPAL` no notebook e usar a mesma métrica em todas as buscas e comparações.
2. Conferir no feedback da Atividade I quais colunas estavam disponíveis antes de o operador ligar. O notebook já remove `duracao_ligacao_seg`; ajustar `COLUNAS_INDISPONIVEIS` se necessário e explicar a decisão no relatório.
3. Confirmar se o tratamento de desbalanceamento por `class_weight='balanced'` é adequado e mantê-lo de forma coerente nos modelos comparados, ou justificar a mudança.

## 2. Completar os modelos

1. Criar um pipeline de Random Forest usando o mesmo conjunto de treino, a mesma validação cruzada estratificada em cinco partes e a mesma métrica principal.
2. Buscar, no mínimo, `n_estimators`, `max_depth` (ou `min_samples_leaf`) e `max_features`. Registrar no notebook todos os valores avaliados. Random Forest não depende de padronização dos atributos numéricos; manter o processamento dentro do pipeline e justificar a escolha comum de atributos.
3. Medir o tempo de ajuste do modelo final e avaliar uma única vez no teste reservado.
4. O enunciado também pede testar Boosting e XGBoosting. Acrescentar esses modelos se forem compatíveis com as bibliotecas permitidas pelo professor; documentar a biblioteca, as configurações avaliadas e eventuais limitações.

## 3. Completar análises e resultados

1. Obter os cinco coeficientes de maior magnitude da regressão logística depois do pré-processamento. Mapear os coeficientes aos nomes das variáveis transformadas e interpretar sinal e magnitude com cuidado.
2. Apresentar as importâncias do Random Forest por impureza (`feature_importances_`) e por permutação (`permutation_importance`). Comparar os atributos destacados com os coeficientes logísticos.
3. Acrescentar os novos modelos às curvas ROC e precisão-recall existentes, para que cada gráfico final mostre todos os classificadores. Explicar por que precisão-recall informa melhor o desempenho quando só cerca de 11% dos clientes aderem.
4. Montar uma única tabela com acurácia, precisão, recall e F1 por classe, matriz de confusão, AUC, average precision, média e desvio-padrão da validação cruzada para a métrica principal e tempo de treinamento final.
5. Para cada modelo, ordenar as pontuações do teste, selecionar os 20% mais altos, contar quantos aderiram, calcular o percentual do total de adesões capturado e a precisão da seleção. Comparar com uma seleção aleatória de 20%, fixando `random_state=42`.
6. Comentar o total de vetores de suporte do SVM e o que esse total sugere sobre a complexidade/custo do modelo.

## 4. Escrever o relatório (até 8 páginas)

Use a estrutura pedida no enunciado: introdução; modelagem e decisões; resultados; recomendação; discussão e conclusão; declaração de uso de IA generativa, se aplicável. Descreva a divisão treino/teste, grades testadas, tamanho da amostra usada na busca SVM e todos os procedimentos que geraram os números.

Na recomendação, considere em conjunto a métrica principal e o desvio-padrão da validação cruzada, o número de adesões capturadas com capacidade de 20%, o tempo de treinamento e a facilidade de explicar o modelo. Se a diferença de desempenho ficar dentro do desvio observado, não declare vantagem clara. Diga também em que situação outro classificador seria preferível.

## 5. Revisar a entrega

1. Executar o notebook do início ao fim, com todas as saídas visíveis, e verificar que a célula de importações funciona no ambiente de entrega.
2. Conferir que o conjunto de teste não foi usado para escolher hiperparâmetros, limiar ou modelo.
3. Conferir que os resultados do relatório são reproduzidos pelo notebook e que o relatório respeita o limite de páginas.
4. Entregar o notebook no GitHub e o relatório no Canvas, conforme o enunciado.
