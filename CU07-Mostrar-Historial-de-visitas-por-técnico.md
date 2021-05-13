### Mostrar Historial de visitas por técnico

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU07 | 
| Descripción | Mostrar la historial de visitas realizadas por técnico, a través de una tabla presentada en la ventana del programa. | 
| Datos de entrada | Nombre técnico |
| Datos de salida | Registros ingresados en la tabla visitas, archivo en formato .txt que almacena la información completa por visita realizada. |
| Actor  | Usuario  |
| Requerimiento base  | RQ07 |
| Precondiciones  | Debe oprimir el botón Historial de visitas, que lo dirige a la ventana correspondiente al historial. |
| Postcondiciones  | El programa debe mostrar en pantalla la información correspondiente a las visitas realizadas, a través de la visualización de la tabla visitas. |
| Mockup  | Se llega a través del botón Historial de visitas. ![Untitled Diagram (19)](https://user-images.githubusercontent.com/69229242/118082100-30c0e380-b382-11eb-8053-a8fb921bf128.png) |


| Actor | Sistema | 
| ------------- | ------------- |
| 1. Registrar el dato Nombre técnico |  |
| 2. Hacer click botón Ver historial |  | 
| | 3. Verificar que el campo no esté vacío |  
| | 4. Verificar que el nombre ingresado exista en tabla |  
| | 5. Mostrar información de tabla en la ventana |  
| 6. Registrar el dato id visita |  |
| 7. Hacer click botón Ver archivo |  | 
| | 8. Verificar que el campo id no esté vacío |  
| | 9. Verificar que el id visita ingresado exista en tabla |  
| | 10. Mostrar archivo de visita en pantalla |  

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 3. Campo Nombre técnico vacío | 3.1 Enviar mensaje en pantalla "Dato Nombre vacío"  |
|  | 3.2 Devolver a pantalla de Historial de visitas realizadas |
| 5. La tabla seleccionada para mostrar la información no existe | 5.1 Enviar mensaje en pantalla "No es posible mostrar la información, intente de nuevo mas tarde" |
| 8. Campo id vacío | 8.1 Enviar mensaje en pantalla "Dato id vacío"  |
|  | 8.2 Devolver a pantalla de Historial de visitas realizadas |
| 9. El id ingresado no existe en la tabla | 9.1 Enviar mensaje en pantalla "el Id ingresado no existe, intente de nuevo"  |
| 10. El archivo seleccionado no existe | 6.1 Enviar mensaje en pantalla "No es posible mostrar la información del archivo" | 
