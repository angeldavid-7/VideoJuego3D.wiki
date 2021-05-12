### Incorporar movimiento de correr
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Incorporar movimiento de correr. |
| Descripción | Incorporar el movimiento de correr al personaje ya creado, el jugador deberá de presionar una de las teclas (W, A, S, D) y también la tecla "Shift" para efectuar esta acción  |
| Datos entrada| Teclas asignadas al movimiento de correr (W,A,S,D) + "Shift" |
| Datos salida| El personaje corriendo |
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |N/A|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Mantener presionada una de las teclas del movimiento (W, A, S, D) y la tecla "Shift"|  |
| | 2. Validar la tecla presionada y que es esta presionando "Shift", si la tecla es "W" mover hacia adelante, si la tecla es "S" mover hacia atrás, si la tecla es "A" mover hacia la izquierda, si la tecla es "D" mover hacia la derecha |
| | 3. Mover el personaje|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Se presiono una tecla que no esta asociada a un movimiento |  |
| | 3.1. No mover el personaje |
| | 3.2. Esperar a que el actor presione otra tecla|

