### Ver historial de visitas

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU08 | 
| Descripción | Visualizar la información registrada por cada visita realizada (historial) | 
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
| 3. Hacer click en botón ver historial |  | 
| 4. Hacer click en botón Volver |  | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 1. Invocación de la lista que contiene a los técnicos | 1.1 No realizar acción  |
| 3. Invocación del método vinculado al botón Ver historial | 3.1 No realizar acción  |
| 4. Invocación del método vinculado al botón Volver | 4.1 No realizar acción  |