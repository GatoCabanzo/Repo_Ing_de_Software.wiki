### Agregar horario técnico
| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU04 | 
| Descripción | Ingresar información de horario laboral del técnico, tal como las fechas disponibles y el rango de tiempo | 
| Datos de entrada | Técnico, días, horas |
| Datos de salida | N/A |
| Actor  | Usuario  |
| Requerimiento base  | RQ02 |
| Precondiciones  | Debe empezar la ejecución de la aplicación oprimiendo el botón que permite iniciar el programa |
| Postcondiciones  | El programa debe ingresar a la ventana escogida por el usuario |
| Mockup  | Se llega oprimiendo el botón de agregar horario ![Untitled Diagram (2)](https://user-images.githubusercontent.com/69229242/116194196-1f2adb00-a6f6-11eb-9769-6d3584224cdd.png) |


### Flujo

| Actor | Sistema | 
| ------------- | ------------- |
| 1. Registrar los datos del horario |  |
| 2. Hacer click botón confirmar |  | 
| | 3. Verificar que no existan campos vacíos |  
| | 4. Verificar fecha/día posterior al día de hoy |  
| | 5. Verificar formato de hora |  
| | 6. Almacenar información |  
| | 7. Confirmar ingreso exitoso de datos a través de mensaje en pantalla | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| 3. Datos vacíos | 3.1 No ejecutar método de almacenamiento  |
|  | 3.2 Enviar mensaje en pantalla "Datos vacíos, diligencie los campos"  |
|  | 3.3 Devolver a pantalla de configuración de horarios con los campos restablecidos (vacíos)  |
| 4. la fecha ingresada es anterior o actual al día | 4.1 Enviar mensaje en pantalla "ingresar fechas posteriores al día actual"  | 
|  | 4.2 Devolver a pantalla de programación de visitas con los campos restablecidos (vacíos)  | 
| 5. Formato de hora incorrecto | 5.1 Enviar mensaje en pantalla "El formato de hora escrito no es el correcto" | 
|  | 5.2 Devolver a pantalla de programación de visitas con los campos restablecidos (vacíos)  |