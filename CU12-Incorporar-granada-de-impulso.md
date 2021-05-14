### Incorporar movimiento de saltar
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Incorporar granada de impulso. |
| Descripción | Incorporar una granada de impulso al personaje ya creado, cuando el jugador presione la tecla “G” se lanzará dicha granada, después de 5 segundos explotará y repelerá al jugador con una gran fuerza en sentido contrario a la granada, estas granadas deben de ser ilimitadas y no tendrán ningún tipo de tiempo de espera al momento de lanzar cada una|
| Datos entrada| Tecla “G” |
| Datos salida| Granada de impulso|
| Actor | Jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |Caso de uso 01|
| Postcondiciones |N/A|
| Mockup| Granada de impulso ![Granada de impulso](https://cl.buscafs.com/www.levelup.com/public/uploads/images/573741/573741.jpg) Granada de impulso en uso ![Captura de pantalla 2021-05-13 224146](https://user-images.githubusercontent.com/79286658/118218155-80fc7c00-b43c-11eb-9a6c-a823986675ee.png) Granada de impulso explotando ![Captura de pantalla 2021-05-13 224214](https://user-images.githubusercontent.com/79286658/118218233-adb09380-b43c-11eb-9ce9-30e66e9557b2.png)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Presionar la tecla "G"|  |
| | 2. Validar la tecla presionada |
| | 3. Generar una granada de impulso y lanzarla al escenario |
| | 4. Esperar 5 segundos después de haber lanzado la granada de impulso |
| | 5. Explotar la granada y repeler al jugador si está dentro del rango de explosión |
