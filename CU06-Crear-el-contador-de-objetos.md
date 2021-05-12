### Crear el contador de objetos
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear el contador de objetos |
| Descripción |Crear un contador el cual indique cuántos objetos se deben de recoger y cuantos ha recogido el jugador, si el número de objetos recogidos por el jugador es el mismo que la cantidad de objetos en el nivel, se debe de abrir una puerta ubicada al final del nivel|
| Datos entrada|Objeto recolectado|
| Datos salida|Numero del contador|
| Actor | Jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |El jugador haya recolectado una llave |
| Postcondiciones | Al llegar el contador a 5 abrir la puerta ubicada al final del nivel |
| Mockup| ![Contador](https://user-images.githubusercontent.com/79286658/117866397-b6e30a00-b25c-11eb-8f97-f135a1646aae.jpg)

| Actor | Sistema|
| -----| ---- |
| 1. El jugador pasa por encima del objeto |  |
| | 2. Comprobar si es el ultimo objeto de la sala |
| | 3. Si es el ultimo objeto de la sala, abrir la puerta del nivel|
| | 4. Si no es el ultimo objeto de la sala sumar 1 al contador de objetos|


