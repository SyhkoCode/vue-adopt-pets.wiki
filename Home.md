![Logo](https://i.ibb.co/dMjfvhz/image.png)
1. [O que é o CodeQualityAssessor e para que serve?](#what)
2. [O que são Code Smells?](#smells)

##  [O que é o CodeQualityAssessor e para que serve?](#what)
A aplicação **CodeQualityAssessor** tem como objetivo auxiliar as equipas de desenvolvimento de software na
**deteção de defeitos de código**. Estes defeitos de código não são bugs (pois não impedem a execução do software),
mas sim representam violações das boas práticas na implementação do software e dificultam a manutenção e
evolução do software por parte das equipas de desenvolvimento.

##  [O que são Code Smells?](#smells)
Estes defeitos são designados na área de engenharia de software por _code smells_ (cheiros no código).
Para a deteção de _code smells_ é necessário utilizar um conjunto de métricas extraídas sobre o código fonte de um
projeto Java, nomeadamente, número de linhas de código do método [LOC_method], complexidade ciclomática do
método [CYCLO_method], número de métodos por classe [NOM_class], número de linhas de código da classe
[LOC_class] e complexidade ciclomática da classe [WMC_class]. Iremos considerar que, sempre que o valor de
uma métrica ou conjunto de métricas ultrapassar um determinado limite, estamos na presença de um sintoma de
defeito de desenho de software (code smell).