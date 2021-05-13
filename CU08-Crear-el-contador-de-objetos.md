### Crear el contador de objetos
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear el contador de objetos |
| Descripción |Crear un contador el cual indique cuántos objetos se deben de recoger y cuantos ha recogido el jugador, el contador solo sumara 1 un objeto cuando reciba el dato emitido por el caso de uso 07 |
| Datos entrada|Objeto recolectado|
| Datos salida|Numero del contador|
| Actor | Jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |Caso de uso 07|
| Postcondiciones | caso de uso 09 |
| Mockup| ![Contador](https://user-images.githubusercontent.com/79286658/117866397-b6e30a00-b25c-11eb-8f97-f135a1646aae.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
|  | 1. Recibe la señal emitida por el caso de uso 07 |
| | 2. Comprueba si el numero del contador  no es igual a 5 |
| | 3. Sumar 1 al contador de objetos|
| | 4. El contador de objetos llega a 5|
| | 4. Mandar una señal al caso de uso 09 de que todos los objetos de la sala han sido recogidos|



