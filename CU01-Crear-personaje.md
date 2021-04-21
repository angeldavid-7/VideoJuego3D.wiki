### Crear personaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear personaje. |
| Descripción | Crear un personaje con las siguientes características: movimiento de cámara tipo FPS libre, debe de poder caminar y correr horizontalmente, debe poder saltar.   |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |N/A|
| Postcondiciones | N/A |
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|