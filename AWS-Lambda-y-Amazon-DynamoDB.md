En este módulo, utilizará AWS Lambda y Amazon DynamoDB para crear un proceso de back-end para manejar las solicitudes de su aplicación web.

![lambda y dinamo](https://cdn-media-1.freecodecamp.org/images/1*DpwCOdwJh84BzmZCuJPLmA.png) 

Esta es la arquitectura a usar en el modulo de AWS

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/490cda7e-0009-4388-bbf7-c0b4d8789213)

# Implementación

## Dynamodb
lo primero debemos ir a la consola de Amazon DynamoDB para crear una nueva tabla de DynamoDB vale la redundancia 
una vez hay elija Crear tabla.

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/6a8358fb-fc58-4914-859b-980fa7ad853a)

Ingrese Rides para el nombre de la tabla. Este campo distingue entre mayúsculas y minúsculas
Ingrese RideId para la clave de partición y seleccione Cadena para el tipo de clave. Este campo distingue entre mayúsculas y minúsculas
Marque la casilla Usar configuración predeterminada y elija Crear

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/bf0d9a47-0ed7-4e99-befb-1b2857e846a1)

Vaya a la página Tablas en la consola de DynamoDB y espere a que se complete la creación de la tabla

[Dynamodb creado](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Creacion%20Dynamodb%20tabla.png?csf=1&web=1&e=hKiNYN)

Desplácese hasta la parte inferior de la sección Resumen de su nueva tabla y elija Información adicional . Tenga en cuenta el ARN. Lo utilizará en la siguiente sección.

## AWS IAM

En consola ahora nos dirigimos a servicio IAM 

nos dirigimos a crear un rol llamado WildRydesLambda y le otorgamos los permisos necesarios para dynamodb(AWSLambdaBasicExecutionRole) y lambda (DynamoDB).

[permisos otorgados](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/permisos%20dynamodb%20y%20lambda.png?csf=1&web=1&e=lAXxoP)


## AWS Lambda

Elija en consola de aws y luego seleccione Lambda 

Haga clic en Crear función

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/acb4cbbd-1acb-4bc9-8aeb-f2c4c5455922)

Mantenga seleccionada la tarjeta predeterminada Autor desde cero
Introduzca RequestUnicorn en el campo Nombre
Seleccione Node.js 16.x  para el tiempo de ejecución (las versiones más recientes de Node.js no funcionarán en este tutorial)
Asegúrese de que Usar un rol existente esté seleccionado en el menú desplegable Cambiar rol de ejecución predeterminado
Seleccione WildRydesLambda en el menú desplegable Rol existente
Haga clic en Crear función

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/c6ce0fac-e7a6-41ad-9d40-3590c6f3be45)

una vez creada abrimos la funcion y nos dirigimos hacia abajo hasta la parte de codigo y reemplace el código existente en el editor de código index.js con el contenido de [requestUnicorn.js](https://webapp.serverlessworkshops.io/serverlessbackend/lambda/requestUnicorn.js)

Elija Deploy

[implementacion lambda](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/implementacion%20funcion%20lambda.png?csf=1&web=1&e=nfLqhk)

Validación de Implementación 

Para esta parte, probará la función que creó con la consola de AWS Lambda

En la pantalla de edición principal de su función, seleccione Prueba y elija Configurar evento de prueba en el menú desplegable

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/c0423372-d4cf-4132-bae8-3c2dbe5af9d9)

Mantén seleccionado Crear nuevo evento 
Ingrese TestRequestEvent en el campo Nombre del evento
Copie y pegue el siguiente evento de prueba en el editor

[testrequestevent](https://xpertgroup1-my.sharepoint.com/:t:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/testrequestevent.txt?csf=1&web=1&e=eSf1us)

Elija Guardar

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/f1e9f566-7c99-46c9-a8bc-3cee9bbf5d57)

En la pantalla principal de edición de funciones, haga clic en Prueba con TestRequestEvent seleccionado en el menú desplegable
validación Resultado de la ejecución
Verifique que la ejecución se haya realizado correctamente y que el resultado de la función sea similar al siguiente

[verificación de ejecución correctamente ](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/validacion%20resultado%20ejecucion%20201.png?csf=1&web=1&e=Qf831n)



