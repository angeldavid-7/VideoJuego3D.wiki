### Incorporar movimiento de caminar
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Incorporar movimiento de caminar. |
| Descripción | Incorporar el movimiento de caminar al personaje ya creado, el jugador podrá presionar la tecla "W" para moverse hacia adelante, la tecla "A" para moverse hacia la izquierda, la tecla "S" para moverse hacia atrás y la tecla "D" para moverse hacia la derecha|
| Datos entrada| Una de las teclas asignadas al movimiento de caminar|
| Datos salida| El personaje caminando |
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |Requerimiento 01|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg) 
## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Presiona la  tecla "W"|  |
| | 2. Validar la tecla presionada|
| |3. Mover el personaje hacia adelante |
| 4. Presiona la  tecla "A"|  |
| |5. Validar la tecla presionada|
| |6. Mover el personaje la izquierda |
| 7. Presiona la  tecla "S"|  |
| |8. Validar la tecla presionada|
| |9. Mover el personaje hacia atrás |
| 10. Presiona la  tecla "D"|  |
| |11. Validar la tecla presionada|
| |12. Mover el personaje hacia la derecha |
|13. Presiona la  tecla "W" y la tecla "A" simultáneamente|  |
| |14. Validar las teclas presionadas|
| |15. Mover el personaje en diagonal hacia adelante e izquierda|
| 16. Presiona la  tecla "W" y la tecla "D" simultáneamente|  |
| |17. Validar las teclas presionadas|
| |18. Mover el personaje en diagonal hacia adelante y derecha|
|19. Presiona la  tecla "S" y la tecla "A" simultáneamente|  |
| |20. Validar las teclas presionadas|
| |21. Mover el personaje en diagonal hacia atrás e izquierda|
|22. Presiona la  tecla "S" y la tecla "D" simultáneamente|  |
| |23. Validar las teclas presionadas|
| |24. Mover el personaje en diagonal hacia atrás y derecha|



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. El jugador presiono una tecla que no esta asociada a un movimiento del personaje|  |
| |  1.1. No mover el personaje |
| | 1.2. Esperar a que el actor presione otra tecla|
| 2. El jugador presiono la tecla "S" y la tecla "W" simultáneamente|  |
| |  2.1. No mover el personaje |
| | 2.2. Esperar a que el actor presione otra tecla|
| 3. El jugador presiono la tecla "A" y la tecla "D" simultáneamente|  |
| |  3.1. No mover el personaje |
| | 3.2. Esperar a que el actor presione otra tecla|
