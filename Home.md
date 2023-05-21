# Classificadores de base line com ajustes dos Hiperparametros

## ENTRADAS

Coordenadas x,y,z

## LABELS

Beams do Tx e Rx apresentados separadamente para os classificadores, este primeiro exemplo esta realizando a classificação do Tx entre (1,8) beams numa configuração de antena  Rx/Tx [1X8]

## SUPPORT VECTOR CLASSIFIER - SVC

Melhores parâmetros{ Kernel = rbf, taxa de aprendizado = 0.01, c = }


<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/8b00c1b8-84cc-43a6-a028-318b38daaf08" width="380" height="300">

<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/e228a565-1909-42fb-8f5e-94dc9c170e56" width="380" height="300">



## k-nearest neighbors - KNN

Melhores parâmetros{ Nro de vizinhos = 158 }

<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/410fc20c-995a-4e62-84a4-a7e998cddcea" width="380" height="300">


## DECISION TREE 

Melhores parâmetros {profundidade da arvore = 7, Quantidade de amostras min nas folhas finais = 150}

<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/33293e50-9e5b-4eb8-b25a-3d15720c6ca2" width="380" height="300">
<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/0a12ff84-f0a7-4214-8703-f94b71e0b650" width="380" height="300">



## RANDOM FOREST

Melhores parâmetros {Nro de arvores = 5, Quantidade de amostras min nas folhas finais: 50}

<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/885efa39-6f10-4fe2-8536-eec70a493412" width="380" height="300">
<img src="https://github.com/JoannaManjarres/teste_de_classificadores/assets/65310634/6a900904-88e2-4318-af72-76226a00e8d8" width="380" height="300">
