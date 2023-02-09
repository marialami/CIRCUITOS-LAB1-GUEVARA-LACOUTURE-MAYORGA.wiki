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

Los voltajes, corrientes y resistencias de cada elemento resistor se puede observar en la siguiente tabla:

![image](https://user-images.githubusercontent.com/78276253/217700663-50413c70-d046-49e2-a6a8-3443bf46ec15.png)

<br>

### Potencias de los elementos y la fuente

Para el cálculo de las potencias de los elementos resistores se multiplicó la resistencia por la corriente al cuadrado, esto para cada uno.

![image](https://user-images.githubusercontent.com/78276253/217710419-fa9e4b05-c7a3-42ee-861d-6d959084cc49.png)

Para la potencia de la fuente se multiplica el voltaje por la corriente, de la siguiente forma:

![image](https://user-images.githubusercontent.com/78276253/217702003-a82ef1f3-5447-4889-8767-f90f96478bfc.png)

De esta forma podemos ver que se cumple la ley de la conservación de la energía, ya que la sumatoria de las potencias de cada elemento resistor es la misma que la potencia dada por la fuente.

<br>

### Valores nominales de los resistores

En el circuito tenemos seis resistencias con distintos valores. Cada una tiene una tolerancia del 5% y son de 1/4W. 

Teniendo en cuenta el código de colores para las resistencias, cada una tendría las siguientes bandas de colores:

![image](https://user-images.githubusercontent.com/78276253/217702635-eadd6cc2-a990-4dc7-b76c-11e07c5d55f0.png)

R1: Marrón, negro, rojo, dorado

R2: Rojo, negro, rojo, dorado

R3: Naranja, negro, rojo, dorado

R4: Naranja, blanco, rojo, dorado

R5: Verde, marrón, rojo, dorado

R6: Azul, rojo, rojo, dorado

<br>

### Resistencias equivalentes

Para encontrar la resistencia total del circuito, debemos reducir las resistencias hasta que quede una sola. Empezamos reduciendo las resistencias R2, R4 y R6, las cuales están en serie.

Al estar en serie, la resistencia equivalente se calcula sumando los valores de cada resistencia. En este caso sería 2k + 3.9k + 6.2k = 12.1k ohms

![image](https://user-images.githubusercontent.com/78276253/217704030-4218d00b-c431-4dec-8e5c-c62caed49ed4.png)

Luego, reducimos esta resistencia con R3. Estas están en paralelo y la resistencia equivalente se calcula de la siguiente forma: 1/R = 1/12.1k + 1/3k lo que nos da un valor de la resistencia equivalente de 2404 ohms.

![image](https://user-images.githubusercontent.com/78276253/217704218-5bde85be-5ade-4bbb-8750-dc1e0b1e6dc6.png)

Finalmente, reducimos esta resistencia con R1 y R5. Estas tres resistencias están en serie por lo que sumamos sus valores para encontrar la resistencia equivalente, 2404 + 1k + 5.1k = 8504 ohms

![image](https://user-images.githubusercontent.com/78276253/217704511-2bd221c2-9fe8-4ec8-9dd0-274fd9f419a8.png)

<br>

# Parte 2, Resultados Simulados
El siguiente es el circuito modelado en el simulador Proteus, con el cual se harán las mediciones de voltaje, corriente y potencia:

![image](https://user-images.githubusercontent.com/78276253/217706572-67c5fffc-5cb1-47da-ac06-2925fbc85691.png)
