### Ver historial de visitas

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU08 | 
| Descripción | Visualizar la información registrada por cada visita realizada, incluyendo calificación y tiempo del servicio empleado por visita | 
| Datos de entrada | Técnico, fecha |
| Datos de salida | N/A |
| Actor  | Usuario  |
| Requerimiento base  | RQ06 |
| Precondiciones  | Debe empezar la ejecución de la ventana oprimiendo el botón Historial |
| Postcondiciones  | El programa debe ingresar a la ventana escogida por el usuario |
| Mockup  | Se llega a través del botón Historial. ![Untitled Diagram (11)](https://user-images.githubusercontent.com/69229242/116199934-4e911600-a6fd-11eb-80c6-59aeeef5b39f.png) |


### Flujo

| Actor | Sistema | 
| ------------- | ------------- |
| 1. Seleccionar técnico |  | 
| 2. Seleccionar fecha |  | 
| | 3. Cargar la información correspondiente a las visitas realizadas por el técnico seleccionado en la fecha registrada | 
| 4. Hacer click en botón ver historial |  | 
|  | 5. Mostrar el archivo que contiene la información seleccionada previamente | 
| 6. Hacer click en botón Volver |  | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 1. Invocación de la lista que contiene a los técnicos | 1.1 No realizar acción  |
| 3. No cargar la información de las visitas realizadas | 3.1 No realizar acción  |
| 4. Invocación del método vinculado al botón Ver historial | 4.1 No realizar acción  |
| 5. No mostrar el archivo con la información seleccionada | 5.1 No realizar acción  |
| 6. Invocación del método vinculado al botón Volver | 6.1 No realizar acción  |