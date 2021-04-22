### Agendar visita

| Campo | Información |  
| ------------- | ------------- |
| Autor  | Alejandro Cabanzo -  21/04/2021 |
| Código | CU01 | 
| Descripción | Almacenar la información que contiene la programación de la visita técnica, la fecha debe ser posterior a hoy y la hora de la visita debe estar disponible en el horario de agendamientos| 
| Datos de entrada | Nombre técnico, fecha visita, hora inicio de visita, hora fin de visita |
| Datos de salida | N/A |
| Actor  | Usuario  |
| Requerimiento base  | RQ01 |
| Precondiciones  | Debe oprimir el botón programar visita que lo dirige a la ventana de diligenciamiento de datos |
| Postcondiciones  | El programa debe regresar a la ventana principal |
| Mockup  | Se llega haciendo click en el botón programar visita. ![imagen_2021-04-21_004831](https://user-images.githubusercontent.com/69229242/115502920-4b001980-a23b-11eb-99c8-6e89f110264a.png) |


### Flujo

| Actor | Sistema |  47.39
| ------------- | ------------- |
| 1. Registrar los datos de la visita |  |
| 2. Hacer click botón confirmar visita |  | 
| | 3. Verificar que no existan campos vacíos |  
| | 4. Verificar fecha posterior al día de hoy |  
| | 5. Verificar hora disponible para asignar visita |  
| | 6. Almacenar información |  
| | 7. Confirmar ingreso exitoso de datos a través de mensaje | 

### Excepciones

| Paso | Solución |  
| ------------- | ------------- |
| Autor  | Usuario  |
| Código | CU01 |  
| Descripción | xxxxxx | 