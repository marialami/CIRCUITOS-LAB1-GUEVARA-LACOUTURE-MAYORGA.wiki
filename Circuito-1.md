# Circuito a analizar
![image](https://user-images.githubusercontent.com/78276253/217693785-ef4e9ad4-2384-48dd-9845-00e48fcfd6ec.png)

<br>

# Parte 1, Resultados Teóricos

### Calculo de corrientes y voltajes
El método con el que se analizará el circuito es el método de mallas. Se toman las mallas de la siguiente forma:
![image](https://user-images.githubusercontent.com/78276253/217695148-041c6ffa-d4b6-4f03-ab26-4054622683a0.png)

Por la ley de Kirchhoff de voltaje, sabemos que la sumatoria de los voltajes en cada malla debe ser igual a 0. Planteamos las ecuaciones de las mallas de la siguiente forma:
![image](https://user-images.githubusercontent.com/78276253/217696729-88b2c93e-860f-44f2-afa0-5e1c4a9d591a.png)

En las que nos quedan como incógnitas i1, i2. Para encontrarlas resolvemos con matrices:
![image](https://user-images.githubusercontent.com/78276253/217696771-a37777c0-a8c6-4a2e-b1af-001a01ad9774.png)

Al resolver, los valores de las corrientes son los siguientes:

i1 = 2.94 mA, i2 = 0.584mA

Una vez tenemos las corrientes podemos encontrar los voltajes para cada resistencia. Usando la ley de Ohm, sabemos que el voltaje sería el valor de la resistencia por el valor de la corriente en cada elemento. Para las resistencias R1 y R5 utilizamos la corriente i1, la respectiva para la malla 1. Para R2, R4 y R6 utilizamos la corriente i2, respectiva a la malla 2. En el caso de R3, la corriente a usar sería i1-i2, la cual podemos llamar i3 y nos da un valor de 2.356mA.

De esta forma, los voltajes para los elementos de la malla 1 son los siguientes:
![image](https://user-images.githubusercontent.com/78276253/217699092-5ed23a44-7a7c-4dc5-abcd-26bb3a77bb69.png)

Verirficamos los voltajes de la siguiente forma:
![image](https://user-images.githubusercontent.com/78276253/217699180-4aa6c0bb-8515-4e95-b3cc-20a28a848ec7.png)

Realizamos las mismas operaciones para los resistores de la malla 2:

![image](https://user-images.githubusercontent.com/78276253/217699831-40ea2e92-9cc9-4013-9e95-207f957c9e0d.png)


<br>

### Potencias de los elementos y la fuente

