### Construir sala
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Construir sala. |
| Descripción | Construir una sala en la cual el jugador pueda utilizar los movimientos y acciones implementadas al personaje en los casos de uso 02, 03, 04 05 y 12 a su vez el jugador podrá interactuar con diferentes elementos del escenario. Dichos elementos son los siguientes: puertas que se puedan abrir oprimiendo la tecla “Tab” al pie de ellas, botones que accionen una puerta a distancia o muevan un objeto del escenario, el jugador podrá interactuar con ellos oprimiendo la tecla “Tab” al pie de estos, objetos que exploten o muevan otros elementos del escenario cuando el jugador les dispare con la pistola incorporada al personaje y sus respectivas acciones del caso de uso 05. |
| Datos entrada| Tecla "Tab", Acciones pertenecientes al caso de uso 05|
| Datos salida| Movimiento de algunos objetos de la sala|
| Actor | jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |Caso de uso 01, Caso de uso 02, Caso de uso 03, Caso de uso 04, Caso de uso 05, Caso de uso 12 |
| Postcondiciones |N/A|
| Mockup| Diseño de la sala ![laboratorio](https://user-images.githubusercontent.com/79286658/115976621-6f0e7400-a535-11eb-9d24-9f5f4ed3a775.png) Boton ![img039](https://user-images.githubusercontent.com/79286658/118214158-d9c81680-b434-11eb-955c-6b12f71a5981.jpg) objetos explosivos ![Oil_Barrel_1 png944615F2-0053-476A-89B4-087AD299181ELarge](https://user-images.githubusercontent.com/79286658/118215098-8a82e580-b436-11eb-88b4-e3200fb331ef.jpg) objeto a disparar ![D_NQ_NP_982081-MLM31234331805_062019-W](https://user-images.githubusercontent.com/79286658/118215394-1432b300-b437-11eb-838d-3d143da32c26.jpg)
***
  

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

> 