### Iniciar la visita - contabilizar tiempo

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU06 | 
| Descripción | Establecer el cronómetro que llevara el tiempo registrado al iniciar y finalizar cada visita | 
| Datos de entrada | iniciar visita, finalizar visita, diagnostico |
| Datos de salida | tiempo registrado, calificación |
| Actor  | Usuario  |
| Requerimiento base  | RQ04 |
| Precondiciones  | Debe ingresar a través del botón iniciar visita |
| Postcondiciones  | El programa debe registrar la información en un archivo/tabla |
| Mockup  | Se llega oprimiendo el botón de iniciar visita  ![Untitled Diagram (8)](https://user-images.githubusercontent.com/69229242/116197134-f278c280-a6f9-11eb-903e-083e556ce934.png) |


### Flujo

| Actor | Sistema | 
| ------------- | ------------- |
| 1. Hacer click botón Empezar tiempo |  | 
|  | 2. Inicia el temporizador | 
| 3. Ingresar diagnóstico |  | 
| 4. Ingresar Calificación |  | 
| 5. Hacer click botón Finalizar tiempo |  | 
|  | 6. Detiene el temporizador | 
|  | 7. Almacena el dato del tiempo | 
| 8. Hacer click botón Finalizar visita |  | 
|  | 9. Verifica que el campo de diagnóstico este diligenciado | 
|  | 10. Almacena la información de la visita en un archivo | 
### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 1. Invocación del método vinculado al botón Empezar tiempo | 3.1 No realizar acción  |
| 2. Invocación del método vinculado al botón Finalizar tiempo | 3.1 No realizar acción  |
| 2. Invocación del método vinculado al botón Calificación | 3.1 No realizar acción  |
| 2. Invocación del método vinculado al botón Finalizar visita | 3.1 No realizar acción  |