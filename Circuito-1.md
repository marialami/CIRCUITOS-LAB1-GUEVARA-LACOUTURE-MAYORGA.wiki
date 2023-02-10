# Circuito a analizar

![image](https://user-images.githubusercontent.com/78276253/217693785-ef4e9ad4-2384-48dd-9845-00e48fcfd6ec.png)

<br>

# Parte 1, Resultados Teóricos

### Calculo de corrientes y voltajes
El método con el que se analizará el circuito es el método de mallas. Se toman las mallas de la siguiente forma:

![image](https://user-images.githubusercontent.com/78276253/217695148-041c6ffa-d4b6-4f03-ab26-4054622683a0.png)

Por la ley de Kirchhoff de voltaje, sabemos que la sumatoria de los voltajes en cada malla debe ser igual a 0. Planteamos las ecuaciones de las mallas de la siguiente forma:

Malla 1:

```math
-25V + (i1) * (1k \Omega ) + (3k \Omega ) * (i1 - i2) + (5.1k \Omega ) * (i1) = 0
```
```math
(9.1k \Omega ) * (i1) - (3k \Omega ) * (i2) = 25V
```
<br>

Malla 2:

```math
(2k \Omega ) * (i2) + (3.9k \Omega ) * (i2) + (6.2k \Omega ) * (i2) + (3k \Omega ) * (i2 - i1) = 0
```

```math
(15.1k \Omega ) * (i2) - (3k \Omega ) * (i1) = 0
```

En las que nos quedan como incógnitas i1, i2. Para encontrarlas resolvemos con matrices:

<table>
  <tr>
    <td>
      <table>
        <tr>
          <td>9100</td>
          <td>-3000</td>
        </tr>
        <tr>
          <td>-3000</td>
          <td>15100</td>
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
      </table>
    </td>
  </tr>
</table>

Al resolver, los valores de las corrientes son los siguientes:

```math
i1 = 2.9amA
```
```math
i2 = 0.584mA
```

Una vez tenemos las corrientes podemos encontrar los voltajes para cada resistencia. Usando la ley de Ohm, sabemos que el voltaje sería el valor de la resistencia por el valor de la corriente en cada elemento. Para las resistencias R1 y R5 utilizamos la corriente i1, la respectiva para la malla 1. Para R2, R4 y R6 utilizamos la corriente i2, respectiva a la malla 2. En el caso de R3, la corriente a usar sería i1-i2, la cual podemos llamar i3 y nos da un valor de 2.356mA.

Para calcular los voltajes de cada elemento usamos la siguiente fórmula:
```math
V = IR
```
De esta forma, los voltajes para los elementos de la malla 1 son los siguientes:

```math
V1 = (1k \Omega ) * (2.94mA) = 2.94V
```
```math
V3 = (3k \Omega ) * (2.356mA) = 7.068V
```
```math
V5 = (5.1k \Omega ) * (2.94mA) = 14.994V
```

Verirficamos los voltajes de la siguiente forma:

```math
Vs = V1 + V3 + V5 = 25V
```
```math
2.94V + 7.068V + 14.994V ≈ 25V
```

Realizamos las mismas operaciones para los resistores de la malla 2:

```math
V2 = (2k \Omega ) * (0.584mA) = 1.168V
```
```math
V3 = (3k \Omega ) * (-2.356mA) = -7.068V
```
```math
V4 = (3.9k \Omega ) * (0.584mA) = 2.278V
```
```math
V6 = (6.2k \Omega ) * (0.584mA) = 3.62V
```
```math
Vs = V2 + V3 + V4 + V6 = 0
```
```math
1.168V - 7.068V + 2.278V + 3.62 ≈ 0V
```

<br>

### Potencias de los elementos y la fuente

Para el cálculo de las potencias de los elementos resistores se multiplicó la resistencia por la corriente al cuadrado, esto para cada uno.

```math
P = I^{2} * R
```
```math
P1 = (2.94mA)^{2} * 1k \Omega = 8.64mW
```
```math
P2 = (0.584mA)^{2} * 2k \Omega = 0.682mW
```
```math
P3 = (2.356mA)^{2} * 3k \Omega = 16.65mW
```
```math
P4 = (0.584mA)^{2} * 3.9k \Omega = 1.33mW
```
```math
P5 = (2.94mA)^{2} * 5.1k \Omega = 44.08mW
```
```math
P6 = (0.584mA)^{2} * 6.2k \Omega = 2.11mW
```

Para la potencia de la fuente se multiplica el voltaje por la corriente, de la siguiente forma:

```math
Pv = VI = (25V) * (2.94mA) = 73.5 mW
```

De esta forma podemos ver que se cumple la ley de la conservación de la energía, ya que la sumatoria de las potencias de cada elemento resistor es la misma que la potencia dada por la fuente.

```math
8.64mW + 0.682mW + 16.65mW + 1.33mW + 44.08mW + 2.11mW = 73.492mW ≈ 73.5mW
```

<br>

### Valores nominales de los resistores

En el circuito tenemos seis resistencias con distintos valores. Cada una tiene una tolerancia del 5% y son de 1/4W. 

Los valores nominales para cada resistencia son los siguientes:

```math
R1 = 1k \Omega
```

```math
R2 = 2k \Omega
```

```math
R3 = 3k \Omega
```

```math
R4 = 3.9k \Omega
```

```math
R5 = 5.1k \Omega
```

```math
R6 = 6.2k \Omega
```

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

Al estar en serie, la resistencia equivalente se calcula sumando los valores de cada resistencia. En este caso sería 

```math
2k \Omega + 3.9k \Omega + 6.2k \Omega = 12.1k \Omega
```

![image](https://user-images.githubusercontent.com/78276253/217704030-4218d00b-c431-4dec-8e5c-c62caed49ed4.png)

Luego, reducimos esta resistencia con R3. Estas están en paralelo y la resistencia equivalente se calcula de la siguiente forma: 

```math
1/R = 1/12.1k \Omega + 1/3k \Omega = 2404 \Omega
```
Lo que nos da un valor de la resistencia equivalente a 2404 ohms. Además, este valor sería la resistencia equivalente de los resistores en paralelo de nuestro circuito (R3 y R4).

![image](https://user-images.githubusercontent.com/78276253/217704218-5bde85be-5ade-4bbb-8750-dc1e0b1e6dc6.png)

Finalmente, reducimos esta resistencia con R1 y R5. Estas tres resistencias están en serie por lo que sumamos sus valores para encontrar la resistencia equivalente: 

```math
2404 \Omega + 1k \Omega + 5.1k \Omega = 8504 \Omega
```

![image](https://user-images.githubusercontent.com/78276253/217704511-2bd221c2-9fe8-4ec8-9dd0-274fd9f419a8.png)

<br>

# Parte 2, Resultados Simulados
El siguiente es el circuito modelado en el simulador Proteus, con el cual se harán las mediciones de voltaje, corriente y potencia:

![image](https://user-images.githubusercontent.com/78276253/217706572-67c5fffc-5cb1-47da-ac06-2925fbc85691.png)

Para calcular el voltaje de los resistores, conectamos un voltímetro a cada extremo de cada resistor, ya que sabemos que el voltaje es la diferencia de potencial en un elemento. Cabe resaltar que es importante tener en cuenta los signos de cada extremos de la resistencia.

Para calcular la corriente, conectamos un amperímetro en serie con el resistor. Abrimos el circuito y usamos el amperímetro para cerrarlo nuevamente.

Para calcular la potencia utilizamos un potenciómetro, en el cual la forma de conectar es una mezcla entre la conexión del voltímetro y del amperímetro. Dos de las patas se conectan en serie con la resistencia, así como con el amperímetro. Las otras dos se conectan a ambos extremos del resistor, como con el voltímetro. La pata que está a la derecha del potenciómetro no se utiliza.

Para el resistor 1 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217710943-943b4147-5fc4-42c0-9614-db6444ffdb28.png)

![image](https://user-images.githubusercontent.com/78276253/217710766-690b9e2d-866c-47a2-9bab-6e7e2d0b84f1.png)

![image](https://user-images.githubusercontent.com/78276253/217712150-8f97a924-d371-48a8-93fe-011cb37a2a14.png)


Para el resistor 2 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217711027-4ecce292-fc73-4c2d-9cf7-a88c21d849a5.png)

![image](https://user-images.githubusercontent.com/78276253/217711543-953ddc1f-6096-4b85-aea0-e6e1101760a4.png)

![image](https://user-images.githubusercontent.com/78276253/217712354-e08877ea-5320-46ae-8767-77c0303b901d.png)


Para el resistor 3 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217711122-3cc3773f-f6d3-4c5a-9a43-c0e3622866a0.png)

![image](https://user-images.githubusercontent.com/78276253/217711632-e7a86180-85e1-401c-9a7d-2c8c34956daf.png)

![image](https://user-images.githubusercontent.com/78276253/217712442-dd1d6fcd-5945-4dc2-b8fe-5c7d179e0f8a.png)


Para el resistor 4 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217711196-03d960f3-ae23-46ec-94c0-691a25129065.png)

![image](https://user-images.githubusercontent.com/78276253/217711750-bff4cab5-5799-4856-b781-2364b8eb454d.png)

![image](https://user-images.githubusercontent.com/78276253/217712566-e0c16fb2-aa0f-4d21-806e-b095b89a2413.png)


Para el resistor 5 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217711361-a9a86819-a457-45a9-84d7-c37c16b9ad37.png)

![image](https://user-images.githubusercontent.com/78276253/217711977-0eebf05e-cf1f-4f61-8e2a-19cddaf75d9f.png)

![image](https://user-images.githubusercontent.com/78276253/217712726-bad98421-67af-4fd6-8e42-d621eb1bd002.png)


Para el resistor 6 se encuentran las siguientes medidas de voltaje, corriente y potencia:
![image](https://user-images.githubusercontent.com/78276253/217711453-ac7ac9cf-cf7b-44a0-84c6-02404162938e.png)

![image](https://user-images.githubusercontent.com/78276253/217711885-85e81060-c721-4514-a226-383c0e0aa8fb.png)

![image](https://user-images.githubusercontent.com/78276253/217712985-42d86863-b653-45cb-a684-847826cef445.png)

