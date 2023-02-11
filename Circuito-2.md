# Circuito a analizar
![image](https://user-images.githubusercontent.com/78441763/217697491-24503f0a-3e81-4e66-b5b5-6a07430fa501.png)
## Cálculo de corrientes y voltajes
El método con el que se analizará el circuito es el método de mallas. Se toman las mallas de la siguiente forma: <br>
![image](https://user-images.githubusercontent.com/78441763/217697634-4a882bd8-122b-4533-a341-67e7022bad02.png) <br>
Por la ley de Kirchhoff de voltaje, sabemos que la sumatoria de los voltajes en cada malla debe ser igual a 0. Planteamos las ecuaciones de las mallas de la siguiente forma: <br>
![image](https://user-images.githubusercontent.com/78441763/217697865-88e2d812-044c-482f-a531-ffddc3ea2c05.png)<br>
En las que nos quedan como incógnitas i1, i2, i3. Para encontrarlas resolvemos con matrices:
![image](https://user-images.githubusercontent.com/78441763/217699187-cbd4dc16-ba18-47ce-b16d-fc48c50caec6.png)<br>
Dando como resultado para las incognitas:<br>
![image](https://user-images.githubusercontent.com/78441763/217699358-85d10e86-91df-480b-ba43-5af1755e0715.png)<br>
Sabiendo las correntes, calculamos los voltajes gracias a la ley de ohm, como se puede ver en la siguiente imágen:<br>
![image](https://user-images.githubusercontent.com/78441763/217699564-4ccebfee-f55a-47c6-9cc5-987166b56c1c.png)
## Cálculo de potencias por elementos resistivos
Una vez sabiendo puedimos calcular las potencias de la siguiente manera:<br>
![image](https://user-images.githubusercontent.com/78441763/217700004-375dc278-ab57-4fad-8211-1af3c121d04b.png)<br>
## Cálculo de la potencia suministrada por la fuente de tensión
Para cacular la potencia suministrada por la fuente de tensión se sumaron todas las potencias de los elementos resistivos para obtener como resultado la potencia de la fuente. Además se calculo el potencia aplicando la formula de P = VI para comprobar la ley de conservación de la energía.<br>
![image](https://user-images.githubusercontent.com/78441763/217702749-7091ad27-fd5c-4a9f-99b4-5634bcfe934e.png)
## Cálculo de de la resistencia total del circuito
Finalmente se aplico la ecuación R = V^2/P con el fin de calcular la resistenacia total del circuito.<br>
![image](https://user-images.githubusercontent.com/78441763/217702985-b8fea8f2-c006-4723-b444-de7b3edba457.png)<br>
# Simulación en proteus
## Corrientes y voltajes para cada uno de los elementos resistivos
**Voltajes de elementos resistivos**<br>
Como se puede ver en la siguiente imágen los voltajes de cada uno de los elemntos resistivo corresponden a los voltajes calculados anteriormente<br>
![image](https://user-images.githubusercontent.com/78441763/217703458-18b4f20c-b077-4891-a8dc-2337e337b8f1.png)


<img width="394" alt="image" src="https://user-images.githubusercontent.com/78512829/218266613-5f5e9ef7-5a3d-482c-93fe-bf13e0b54523.png">

<img width="392" alt="image" src="https://user-images.githubusercontent.com/78512829/218266639-09f735a1-01d3-4212-b032-8d6bfe7ec558.png">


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
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{mso-number-format:Fixed;
	text-align:center;
	border:.5pt solid windowtext;}
-->
</style>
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
















































































