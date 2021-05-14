### Implementar puerta con mensaje de victoria
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Implementar puerta con mensaje de victoria |
| Descripción |Implementar una puerta gigante al final de la sala creada en el caso de uso 07, la cual solo se podrá abrir si el jugador recolecta todos los objetos escondidos en la sala, es decir cuando el caso de uso 08 emita la señal de que todos los objetos han sido recolectados. Cuando el jugador pase a través de la puerta se deberá de mostrar en pantalla el siguiente texto “GANASTE!”, y dos botones: uno que redirige al menú principal del requerimiento ?? y otro que cierra el juego.|
| Datos entrada |Señal emitida por el caso de uso 08 |
| Datos salida |N/A|
| Actor | Jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |Caso de uso 08 |
| Postcondiciones | Caso de uso 10|
| Mockup| Puerta gigante ![puerta grande](https://user-images.githubusercontent.com/79286658/118216170-9ec7e200-b438-11eb-9da6-fa873ecea28d.png)Pantalla al ganar el nivel ![ganaste](https://user-images.githubusercontent.com/79286658/115977515-974ea080-a53e-11eb-8881-1f836f46735b.jpg)

## Flujo
| Actor | Sistema|
| -----| ---- |
| | 1. Se recibe la señal emitida por el caso de uso 08|
| | 2. Se abre la puerta gigante al final de la sala|
| 3. El jugador pasa por la puerta al final del nivel|  |
| | 4. Comprobar que la posición del jugador coincide con la posición de la puerta |
| | 5.  Mostrar el mensaje "GANASTE" y los dos botones: redirigir al menú principal y cerrar el juego |



