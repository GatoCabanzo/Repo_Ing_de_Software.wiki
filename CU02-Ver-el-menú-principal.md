### Ver el menú principal

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU02 | 
| Descripción | Mostrar la ventana que contiene las cuatro opciones principales para crear, modificar, cancelar e iniciar las visitas. | 
| Datos de entrada | N/A |
| Datos de salida | N/A |
| Actor  | Usuario  |
| Requerimiento base  | RQ02 |
| Precondiciones  | Debe oprimir el botón Menú principal, que lo dirige a la ventana de las opciones establecidas para el agendamiento de visitas. |
| Postcondiciones  | El programa debe continuar a la ventana de la opción que escoja el usuario, entre las cuales debe elegir: Crear nueva visita, Modificar visita, Cancelar visita, e Iniciar visita. |
| Mockup  | Se llega haciendo click en el botón Menú principal.  ![Untitled Diagram (13)](https://user-images.githubusercontent.com/69229242/118075848-82fc0780-b376-11eb-843a-e558e9805768.png) |


### Flujo

| Actor | Sistema | 
| ------------- | ------------- |
| 1. Hacer click botón Crear nueva visita |  |
|  | 1.1 Abrir ventana Crear nueva visita |  
| 2. Hacer click botón Modificar visita |  | 
|  | 2.1 Abrir ventana Modificar visita | 
| 3. Hacer click botón Cancelar visita |  | 
|  | 3.1 Abrir ventana Cancelar visita | 
| 4. Hacer click botón Iniciar visita |  | 
|  | 4.1 Abrir ventana Iniciar visita | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 1. botón Crear visita no funciona | 1.1 No ejecuta método invocador de ventana  |
|  | 1.1 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |
| 2. botón Modificar visita no funciona | 2.1.1 No ejecuta método invocador de ventana  |
|  | 2.1 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |
| 3. botón Cancelar visita no funciona | 2.2.1 No ejecuta método invocador de ventana  |
|  | 3.2 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |
| 4. botón Iniciar visita no funciona | 2.2.1 No ejecuta método invocador de ventana  |
|  | 4.2 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |