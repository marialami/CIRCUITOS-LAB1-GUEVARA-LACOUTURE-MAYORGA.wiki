# Circuito a analizar
![image](https://user-images.githubusercontent.com/78441763/217697491-24503f0a-3e81-4e66-b5b5-6a07430fa501.png)
<br>
# Parte 1, Resultados Teóricos

## Cálculo de corrientes y voltajes
El método con el que se analizará el circuito es el método de mallas. Se toman las mallas de la siguiente forma: <br>
![image](https://user-images.githubusercontent.com/78441763/217697634-4a882bd8-122b-4533-a341-67e7022bad02.png) <br>
Por la ley de Kirchhoff de voltaje, sabemos que la sumatoria de los voltajes en cada malla debe ser igual a 0. Planteamos las ecuaciones de las mallas de la siguiente forma: <br>

Malla 1:

```math
-25V + (1k \Omega ) * (i1) + (3k \Omega ) * (i1 - i2) + (5.1k \Omega ) * (i1 - i3) = 0
```
```math
(1k \Omega ) * (i1) + (3k \Omega ) * (i1) - (3k \Omega ) * (i2) + (5.1k \Omega ) * (i1) - (5.1k \Omega ) * (i3) = 25V
```
```math
(9.1k \Omega ) * (i1) - (3k \Omega ) * (i2) - (5.1k \Omega ) * (i3) = 25V
```
<br>

Malla 2:

```math
(2k \Omega ) * (i2) + (3.9k \Omega ) * (i2) + (6.2k \Omega ) * (i2 - i3) + (3k \Omega ) * (i2 - i1) = 0
```
```math
(2k \Omega ) * (i2) + (3.9k \Omega ) * (i2) + (6.2k \Omega ) * (i2) - (6.2k \Omega ) * (i3) + (3k \Omega ) * (i2) - (3k \Omega ) * (i1) = 0
```
```math
- (3k \Omega ) * (i1) + (15.1k \Omega) * (i2) - (6.2k \Omega ) * (i3) = 0
```
<br>

Malla 3:

```math
(6.8k \Omega ) * (i3) + (5.1k \Omega ) * (i3 - i1) + (6.2k \Omega ) * (i3 - i2) + (9.1k \Omega ) * (i3) + (8.2k \Omega) * (i3)= 0
```
```math
(6.8k \Omega ) * (i3) + (5.1k \Omega ) * (i3) - (5.1k \Omega ) * (i1) + (6.2k \Omega ) * (i3) - (6.2k \Omega ) * (i2) + (9.1k \Omega ) * (i3) + (8.2k \Omega) * (i3)= 0
```
```math
- (5.1k \Omega ) * (i1) - (6.2k \Omega ) * (i2) + (35.4k \Omega) * (i3) = 0
```

En las que nos quedan como incógnitas i1, i2, i3. Para encontrarlas resolvemos con matrices:
<table>
  <tr>
    <td>
      <table>
        <tr>
          <td>9100</td>
          <td>-3000</td>
          <td>-5100</td>
        </tr>
        <tr>
          <td>-3000</td>
          <td>15100</td>
          <td>-6200</td>
        </tr>
        <tr>
          <td>-5100</td>
          <td>-6200</td>
          <td>35400</td>
        </tr>
      </table>
    </td>
    <td>
      <table>
        <tr>
          <td>i1</td>
        </tr>
        <tr>
          <td>i2</td>
        </tr>
        <tr>
          <td>i3</td>
        </tr>
      </table>
    </td>
    <td>
<p> = </p>
      <table>
        <tr>
          <td>25</td>
        </tr>
        <tr>
          <td>0</td>
        </tr>
        <tr>
          <td>0</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

Dando como resultado para las incognitas:<br>
```math
i1 = 3.432mA
```
```math
i2 = 9.535mA
```
```math
i3 = 6.615mA
```

Sabiendo las corrientes, calculamos los voltajes gracias a la ley de ohm, por medio de la fórmula:<br>
```math
V = IR
```
Los voltajes quedarían de la siguiente manera:

Malla 1:
```math
V1 = (3.432mA) * (1k \Omega) = 3.432V
```
```math
V3 = (3.432mA - 0.953mA) * (3k \Omega) = 7.435V
```
```math
V5 = (3.432mA - 0.661mA) * (5.1k \Omega) = 14.130V
```

Malla 2:
```math
V2 = (0.953mA) * (2k \Omega) = 1.907V
```
```math
V4 = (0.953mA) * (3.9k \Omega) = 3.718V
```
```math
V6 = (0.953mA - 0.661mA) * (6.2k \Omega) = 1.810V
```
```math
V3 = (0.953mA - 3.432mA) * (3k \Omega) = -7.435V
```

Malla 3:
```math
V7 = (0.661mA) * (6.8k \Omega) = 4.498V
```
```math
V8 = (0.661mA) * (8.2k \Omega) = 5.424V
```
```math
V9 = (0.661mA) * (9.1k \Omega) = 6.019V
```
```math
V6 = (0.953mA - 0.661mA) * (6.2k \Omega) = -1.810V
```
```math
V5 = (3.432mA - 0.661mA) * (5.1k \Omega) = -14.130V
```

## Cálculo de potencias por elementos resistivos
Una vez sabiendo los voltajes, se puede calcular las potencias de la siguiente manera:<br>
```math
P = V^{2}/R
```
```math
P1 = (3.432V)^{2}/(1k \Omega)=11.778mW
```
```math
P2 = (1.907V)^{2}/(2k \Omega)=1.818mW
```
```math
P3 = (7.435V)^{2}/(3k \Omega)=18.426mW
```
```math
P4 = (3.718V)^{2}/(3.9k \Omega)=3.544mW
```
```math
P5 = (14.130V)^{2}/(5.1k \Omega)=39.148mW
```
```math
P6 = (1.810V)^{2}/(6.2k \Omega)=0.528mW
```
```math
P7 = (4.498V)^{2}/(6.8k \Omega)=2.975mW
```
```math
P8 = (5.424V)^{2}/(8.2k \Omega)=3.587mW
```
```math
P9 = (6.019V)^{2}/(9.1k \Omega)=3.981mW
```

## Cálculo de la potencia suministrada por la fuente de tensión
Para calcular la potencia suministrada por la fuente de tensión se sumaron todas las potencias de los elementos resistivos para obtener como resultado la potencia de la fuente. Además se calculo el potencia aplicando la fórmula de P = VI para comprobar la ley de conservación de la energía.<br>
```math
P1+P2+P3+P4+P5+P6+P7+P8+P9=0.0858W
```
```math
P=(25V) * (i1) = (25V) * (3.432mA) = 0.0858W
```

## Cálculo de de la resistencia total del circuito
Finalmente se aplico la ecuación de resistencia igual al voltaje al cuadrado sobre la potencia, con el fin de calcular la resistencia total del circuito.<br>
```math
R=(25V)^{2}/0.0858W = 7284.382\Omega
```
# Parte 2, Resultados simulados
## Corrientes y voltajes para cada uno de los elementos resistivos
**Voltajes de elementos resistivos**<br>
Como se puede ver en la siguiente imagen los voltajes de cada uno de los elementos resistivos corresponden a los voltajes calculados anteriormente: <br>
![image](https://user-images.githubusercontent.com/78441763/217703458-18b4f20c-b077-4891-a8dc-2337e337b8f1.png)

**Corrientes de las mallas**<br>
A continuación, se puede observar la corriente calculada en cada una de las mallas: <br>
<img width="394" alt="image" src="https://user-images.githubusercontent.com/78512829/218266613-5f5e9ef7-5a3d-482c-93fe-bf13e0b54523.png">

**Potencias de cada uno de los elementos resistivos**<br>
De acuerdo con la imagen, se observa que los resultados calculados anteriormente de la potencia son correctos: <br>
<img width="392" alt="image" src="https://user-images.githubusercontent.com/78512829/218266639-09f735a1-01d3-4212-b032-8d6bfe7ec558.png">
