# Parte 3, Análisis de resultados 
En las tablas 1 y 2, se presentan los voltajes que pasan por las resistencias, las corrientes de la mallas y las potencias calculadas por cada resistencia, cada uno de estos tiene los valores teóricos, simulados, medidos, cada uno con sus  % de error, tener en cuneta que los voltajes están con unidades de Voltios(V), las corrientes con unidades de miliAmperios (mA) y las potencias con unidades de miliWatts (mW). 

En la tablas 1 y 2 se presentan los valores teóricos, se hace referencia al valor que fue calculado manualmente en la parte 1 de la práctica del laboratorio. Mientras que el valor simulado, es aquel valor que fue observado en proteus en donde se realizó la simulación con las distintas herramientas de medición, parte 2 de la práctica. Por otro lado, la columna de valor medido, indica los valores que fueron calculados en la práctica presencial, por medio del circuito montado en la protoboard, de allí se midió tanto el voltaje como la corriente, por medio de un multímetro, teniendo en cuenta que se tenía una fuente de energía conectada a la protoboard. En el caso de la potencia, se calculó a través de los valores medidos obtenidos. 

En cuanto al porcentaje de error se calculó por medio de la siguiente formula: 

```math
Porcentaje Error= [(Valor medido - Valor Teórico) / Valor Teórico ] * 100
```

De acuerdo a los resultados obtenidos del % de error en la tabla 1 y 2, se puede analizar que cuando el porcentaje está cercano a 0, es que la medida es coherente con el resultado esperado según lo calculado en el primer paso de la práctica, mientras que si el resultado está muy superior a 0 hace referencia a que el valor obtenido no tiene similitud con lo esperado, por lo tanto puede que haya una mejora en la construcción del circuito en la protoboard o una variación según el voltaje que estaba dando la fuente de energía que viene a ser la batería dentro del circuito. De igual sucedió, con los % de error que están con valores negativos, indicando que el valor que se obtuvo en la medición está por debajo del resultado que se tenía previsto. Cabe resaltar que hay valores que dieron el mismo resultado, pero aun así al aplicar la formula no da exactamente 0, sino -0.37 o 0.50 por ejemplo. 

Por lo tanto se puede concluir que si los valores de % de error están cercanos a 0 siendo negativos o positivos, se ha realizado la práctica de manera ideal, pero si los valores están por debajo o por encima de lo esperado, significa que el circuito puede tener mejoras en su construcción, los elementos de medición pueden afectar al resultado o en su defecto la fuente de energía no está dando el valor exacto que se pide en la práctica de laboratorio. De esta forma, basándonos en los porcentajes de error, notamos que los valores de voltaje para ambos circuitos tienen porcentajes de error bastante pequeños, así como los valores de las resistencias. Por otro lado, los porcentajes de error de las corrientes calculadas son bastante altos, siendo los valores drásticamente distintos a los calculados en la parte teórica y en la simulada. Esto puede deberse, como mencionado anteriormente, a la fuente de energía que no siempre daba los valores exactos sino que llegaba a variar un poco, así como otros factores como el ruido que pueden afectar al circuito.


## Tabla 1: Voltajes, corrientes y potencias del circuito 1
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/natal/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/natal/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">

Parámetro | Valor   teórico | Valor   simulado | Valor medido | %Error
-- | -- | -- | -- | --
V1 | 2.94 | 2.94 | 3.03 | 3.06
V2 | 1.168 | 1.17 | 1.18 | 1.03
V3 | 7.068 | 7.07 | 7.11 | 0.59
V4 | 2.278 | 2.28 | 2.26 | -0.79
V5 | 14.994 | 15 | 14.9 | -0.63
V6 | 3.62 | 3.62 | 3.67 | 1.38
I1 | 2.94 | 2.94 | 2.01 | -31.63
I2 | 0.584 | 0.584 | 1.4 | 139.73
I3 | 2.356 | 2.356 | 2.3 | -2.38
P1 | 8.64 | 8.64 | 9.46 | 9.55
P2 | 0.682 | 0.682 | 0.71 | 4.70
P3 | 16.65 | 16.6 | 17.31 | 3.98
P4 | 1.33 | 1.33 | 1.34 | 1.06
P5 | 44.08 | 44.1 | 44.58 | 1.14
P6 | 2.11 | 2.11 | 2.17 | 2.96


</body>

</html>

## Tabla 2: Voltajes, corrientes y potencias del circuito 2
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/natal/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/natal/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">

Parámetro | Valor   teórico | Valor   simulado | Valor medido | %Error
-- | -- | -- | -- | --
V1 | 3.43 | 3.43 | 3.5 | 1.98
V2 | 1.91 | 1.91 | 1.9 | -0.37
V3 | 7.44 | 7.44 | 7.4 | -0.47
V4 | 3.72 | 3.72 | 3.7 | -0.48
V5 | 14.13 | 14.1 | 14.2 | 0.50
V6 | 1.81 | 1.81 | 1.8 | -0.57
V7 | 4.50 | 4.5 | 4.4 | -2.18
V8 | 5.42 | 5.42 | 5.3 | -2.29
V9 | 6.02 | 6.02 | 6.1 | 1.35
I1 | 3.43 | 3.43 | 3.5 | 1.98
I2 | 0.95 | 0.95 | 6.4 | 571.56
I3 | 0.66 | 0.66 | 4.5 | 580.79
P1 | 11.78 | 11.8 | 12.13 | 2.98
P2 | 1.82 | 1.82 | 1.85 | 1.83
P3 | 18.43 | 18.4 | 18.82 | 2.13
P4 | 3.54 | 3.55 | 3.62 | 2.19
P5 | 39.15 | 39.2 | 40.09 | 2.40
P6 | 0.53 | 0.53 | 0.52 | -1.93
P7 | 2.98 | 2.98 | 2.92 | -1.70
P8 | 3.59 | 3.59 | 3.53 | -1.50
P9 | 3.98 | 3.98 | 4.13 | 3.74

</body>

</html>
