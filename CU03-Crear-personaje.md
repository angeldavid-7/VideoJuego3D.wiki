### Crear personaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear personaje. |
| Descripción | Crear un personaje con las siguientes características: movimiento de cámara tipo FPS libre, debe de poder caminar y correr horizontalmente, debe poder saltar.   |
| Datos entrada| movimiento del personaje|
| Datos salida| N/A |
| Actor | jugador |
| Requerimiento  base  | RQ03|
| Precondiciones  |N/A|
| Postcondiciones | N/A |
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg) ![img032](https://user-images.githubusercontent.com/79286658/115976109-446dec80-a530-11eb-9e21-d9e55e114857.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. presionar una tecla para mover el personaje o mover el mouse para manejar la vista del personaje |  |
| | 2. Validar movimiento se efectuó para mover el personaje  |
| | 3. mover el personaje|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. se presiono una tecla que no esta asociada a un movimiento | 3.1. no mover el personaje  |
|  | 3.2. esperar a que el actor presione otra tecla|
