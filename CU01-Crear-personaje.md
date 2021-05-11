### Crear personaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear personaje. |
| Descripción | Crear un personaje que pueda ser controlado por el jugador utilizado el teclado y el ratón durante los niveles del juego, debe de tener vista en primera persona la cual se va a poder mover respetando la motricidad del personaje.|
| Datos entrada|  movimiento del mouse|
| Datos salida| vista del personaje moviéndose |
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |N/A|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg) ![img032](https://user-images.githubusercontent.com/79286658/115976109-446dec80-a530-11eb-9e21-d9e55e114857.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1.  mover el mouse para manejar la vista del personaje |  |
| | 2. Validar el movimiento se efectuó para mover la vista del personaje  |
| | 3. mover el personaje|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. el jugador intenta mover la vista del personaje hacia un ángulo inalcanzable |  |
| | 3.1. dejar la vista del personaje en el ultimo movimiento valido hecho por el jugador |
|  | 3.2. esperar a que el jugador mueva la vista del personaje a un ángulo permitido|
