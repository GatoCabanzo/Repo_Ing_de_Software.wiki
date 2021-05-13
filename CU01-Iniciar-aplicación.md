### Iniciar aplicación

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU01 | 
| Descripción | Iniciar el programa, Mostrar la ventana principal de acceso a la aplicación. | 
| Datos de entrada | N/A |
| Datos de salida | N/A |
| Actor  | Usuario  |
| Requerimiento base  | RQ01 |
| Precondiciones  | Debe empezar la ejecución de la aplicación oprimiendo el botón que permite iniciar el programa |
| Postcondiciones  | El programa debe ingresar a la ventana escogida por el usuario, de acuerdo a las dos opciones presentadas: Menú principal e Historial de visitas |
| Mockup  | Se llega iniciando la aplicación/programa. ![Untitled Diagram (12)](https://user-images.githubusercontent.com/69229242/118074600-e0428980-b373-11eb-8705-2f9198e49c44.png)

 |


### Flujo

| Actor | Sistema | 
| ------------- | ------------- |
| 1. Iniciar aplicación |  | 
| 2.1 Hacer click botón Menú principal |  | 
|  | 2.1.1 Abrir ventana del Menú principal | 
| 2.2 Hacer click botón Historial de visitas |  | 
|  | 2.2.1 Abrir ventana Historial de visitas | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 1. El programa no inicia | 1.1 No ejecutar programa  |
|  | 1.1 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |
| 1.1 Invocación del método vinculado al botón Programación de visita | 1.1 No ejecutar método invocador de ventana  |
|  | 1.2 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |
| 1.2 Invocación del método vinculado al botón Historial de visitas | 2.1 No ejecutar método invocador de ventana  |
|  | 1.2 Enviar mensaje en pantalla "Ha ocurrido un error, inténtelo de nuevo"  |