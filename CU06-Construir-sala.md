### Construir sala
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Construir sala. |
| Descripción | Construir una sala en la cual el jugador pueda utilizar los movimientos y acciones implementadas al personaje en los casos de uso 02, 03, 04 y 05, a su vez el jugador podrá interactuar con diferentes elementos del escenario. Dichos elementos son los siguientes: puertas que se puedan abrir oprimiendo la tecla “Tab” al pie de ellas, botones que accionen una puerta a distancia o muevan un objeto del escenario, el jugador podrá interactuar con ellos oprimiendo la tecla “Tab” al pie de estos, objetos que exploten o muevan otros elementos del escenario cuando el jugador les dispare con la pistola incorporada al personaje y sus respectivas acciones del caso de uso 05. |
| Datos entrada| Tecla "Tab", Acciones pertenecientes al caso de uso 05|
| Datos salida| Movimiento de algunos objetos de la sala|
| Actor | jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |Caso de uso 01, Caso de uso 02, Caso de uso 03, Caso de uso 04, Caso de uso 05 |
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Oprime la tecla  "Tab" al pie de una puerta no controlada por un boton|  |
| | 2. Validar la tecla presionada |
| | 3. Mover la puerta para crear el efecto de que se esta abriendo  |
| 4. Oprime la tecla "Tab" al pie de un boton| |
| | 5. Validar la tecla presionada |
| | 6. Mover el objeto vinculado al boton|
| 7. Dispara a un explosivo| |
| | 8. Mostar efecto de explosión y dejar paticulas del objeto por el suelo de la sala|
| 9. Dispara a un objeto que puede mover a otros| |
| | 10. Validar si el objeto se puede accionar disparandole|
| | 11. Mover el elemento al cual esta vinculado|

