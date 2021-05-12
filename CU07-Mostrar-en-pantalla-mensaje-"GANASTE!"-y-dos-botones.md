### Mostrar en pantalla mensaje "GANASTE!" y dos botones
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Mostrar en pantalla mensaje "GANASTE!" y dos botones |
| Descripción |Mostrar en pantalla el siguiente texto “Fin de la prueba, Ganaste!” y dos botones: uno que redirige al menú principal y otro que cierra el juego. Esto solo se debe de mostrar cuando el jugador pase por la puerta al final del nivel|
| Datos entrada |Ubicación del jugador, ubicación de la puerta|
| Datos salida |N/A|
| Actor | Jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |El jugador haya pasado por la puerta al final del nivel |
| Postcondiciones | Redirigir al jugador a la opción que haya tomado por medio de los botones|
| Mockup| Pantalla al ganar el nivel ![ganaste](https://user-images.githubusercontent.com/79286658/115977515-974ea080-a53e-11eb-8881-1f836f46735b.jpg)

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. El jugador pasa por la puerta al final del nivel|  |
| | 2. Comprobar que la posición del jugador coincide con la posición de la puerta |
| | 2. Si la posición del jugador y la puerta es la misma, mostrar el mensaje y los dos botones |
| 3. El Jugador da click en el botón "menú principal" | |
| | 4. Redirigir al menú principal|
| 5. El Jugador da click en el botón "salir del juego" | |
| | 6. Cerrar el juego|


