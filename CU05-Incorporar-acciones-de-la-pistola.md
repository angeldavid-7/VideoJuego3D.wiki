### Incorporar acciones de la pistola
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Incorporar acciones de la pistola. |
| Descripción | Incorporar la acción de disparar a la pistola del personaje ya creado, el jugador deberá de de presionar el "click izquierdo del mouse"  para soltar una bala, a su vez si mantiene oprimido el "click derecho" del mouse se deberá de mostrar la mira del arma para mas precisión, en pantalla se debe de mostrar el numero de balas que posee el cargador del arma, cada cargador debe de tener 10 balas y cuando el numero de balas llegue a cero el personaje deberá de recargar el arma automáticamente, el numero de de recargas que se puede hacer es ilimitado, también el jugador podrá recargar el arma manualmente presionando la tecla "R"|
| Datos entrada| Click izquierdo, click derecho, tecla "R"|
| Datos salida| acciones Correspondientes del arma, nombre del objeto contra el que choco la bala disparada|
| Actor | jugador |
| Requerimiento  base  | RQ01|
| Precondiciones  |Caso de uso 01|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg) modo apuntar del arma ![img038](https://user-images.githubusercontent.com/79286658/118213875-66bea000-b434-11eb-80ec-0497afa5798a.jpg)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Presiona el click izquierdo del mouse|  |
| | 2. Validar el click realizado con el mouse |
| | 3. Dispara una bala desde el arma |
| 4. Mantiene presionado el click derecho| |
| | 5. Validar el click realizado con el mouse |
| | 6. Mover la pistola en frete de la vista del personaje para que se pueda ver por la mira del arma|
| 7. Disparando con el arma gasta las diez balas del cargador| |
| | 8. Recargar otras 10 balas al cargador del arma|
| 9. Presiona la tecla "R"| |
| | 10. Recargar el numero de balas faltantes al cargador del arma|
