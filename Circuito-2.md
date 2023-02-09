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


































































































