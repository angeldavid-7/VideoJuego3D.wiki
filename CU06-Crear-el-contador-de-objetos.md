### Crear el contador de objetos
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Angel David Urrego Linares - 21/04/2021 |
| Nombre | Crear el contador de objetos |
| Descripción |Crear un contador el cual indique cuántos objetos se deben de recoger y cuantos ha recogido el jugador, si el número de objetos recogidos por el jugador es el mismo que la cantidad de objetos en el nivel, se debe de abrir una puerta ubicada al final del nivel|
| Datos entrada|Objeto recolectado|
| Datos salida|Numero del contador|
| Actor | jugador |
| Requerimiento  base  | RQ02|
| Precondiciones  |El jugador haya recolectado una llave |
| Postcondiciones | al llegar el contador a 5 abrir la puerta ubicada al final del nivel |
| Mockup| En proceso de construcción. prototipo 1 ![nivel 1](https://user-images.githubusercontent.com/79286658/115931548-ec13ed80-a450-11eb-8b63-e4efab00ae86.png) objeto a buscar ![img033](https://user-images.githubusercontent.com/79286658/115976126-67989c00-a530-11eb-88ba-b1457c3e8cb3.jpg) Diseño artístico del nivel ![laboratorio](https://user-images.githubusercontent.com/79286658/115976621-6f0e7400-a535-11eb-9d24-9f5f4ed3a775.png) pantalla al ganar el nivel ![ganaste](https://user-images.githubusercontent.com/79286658/115977515-974ea080-a53e-11eb-8881-1f836f46735b.jpg)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. el jugador pasa por encima del objeto |  |
| | 2. comprobar si es el ultimo objeto de la sala |
| | 3. si es el ultimo objeto de la sala, abrir la puerta del nivel|
| | 4. si no es el ultimo objeto de la sala sumar 1 al contador de objetos|


