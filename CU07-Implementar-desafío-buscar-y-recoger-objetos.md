### Implementar desafío buscar y recoger objetos
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Implementar desafío buscar y recoger objetos |
| Descripción | Implementar a la sala creada en el caso de uso 06, un desafío el cual  el jugador trate de buscar y recoger 5 objetos escondidos por toda la sala, el jugador podrá recolectar los objetos pasándole con el personaje por encima, algunos de los objetos deberán de estar escondidos en habitaciones pequeñas en las cuales sea necesario interactuar con elementos del escenario para poder recoger el objeto, otros elementos a recolectar deberán de estar en puntos altos para que el jugador pueda emplear su destreza con el personaje para alcanzar dichas llaves|
| Datos entrada| N/A |
| Datos salida| Objeto recolectado  |
| Actor | jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |Caso de uso 06|
| Postcondiciones |N/A|
| Mockup| ![mockup personaje (2)](https://user-images.githubusercontent.com/79286658/115628516-6106ec00-a2c6-11eb-8ea9-f9e4f20ecc9a.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Pasar por encima del objeto recolectable|  |
| | 2. Destruir el objeto |
| | 3. Mandar una señal al contador del caso de uso 08 de que el jugador a recolectado un objeto|

