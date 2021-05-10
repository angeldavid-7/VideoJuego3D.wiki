### Incorporar movimiento de caminar
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Incorporar movimiento de caminar. |
| Descripción | Incorporar el movimiento de caminar al personaje ya creado, el jugador deberá de presionar una de las teclas (W, A, S, D" para efectuar esta acción |
| Datos entrada| teclas asignadas al movimiento de caminar (W,A,S,D) |
| Datos salida| el personaje caminando |
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |N/A|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg) ![img032](https://user-images.githubusercontent.com/79286658/115976109-446dec80-a530-11eb-9e21-d9e55e114857.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Mantener presionada una de las teclas del movimiento (W, A, S, D)|  |
| | 2. Validar la tecla presionada, si la tecla es "W" mover hacia adelante, si la tecla es  "S" mover hacia atrás, si la tecla es "A" mover hacia la izquierda, si la tecla es "D" mover hacia la derecha |
| | 3. mover el personaje|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. se presiono una tecla que no esta asociada a un movimiento | 3.1. no mover el personaje  |
|  | 3.2. esperar a que el actor presione otra tecla|

