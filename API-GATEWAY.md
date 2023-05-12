En este módulo, utilizará Amazon API Gateway para exponer la función Lambda que creó en el módulo anterior como una API RESTful

![APIGATEWAY](https://www.prolim.com/wp-content/uploads/2019/09/amazon-api-gatewat-1.jpg)

Esta es la arquitectura a usar en el modulo de AWS

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/b6a88a01-0152-4637-8c3d-cda612c45e14)

# Implementación

lo primero es ir a consola y dirigirnos al servicio API Gateway

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/e4d02b55-bca1-4295-abdd-bc6e6f5dd7c4)

Debajo de la sección Crear nueva API , asegúrese de que Nueva API esté seleccionada

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/64c4b8a1-974f-40c0-aedc-587faeb0bb1d)

Elija Crear API 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/66c41d35-ba9e-4881-a680-b8b9619b3094)

## api creada 

[api gateway](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/API%20Gateway%20creada.png?csf=1&web=1&e=FNqtZ5)

En el panel de navegación izquierdo, haga clic en Recursos en su API de WildRydes

En el menú desplegable Acciones , seleccione Crear recurso
Ingrese ride como Nombre del recurso

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/9967dd03-090d-4c16-8c7d-59b48dadde02)

Asegúrese de que Resource Path esté configurado para montar
Seleccione Habilitar API Gateway CORS para el recurso
Haga clic en Crear recurso

[recurso api gateway](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Creacion%20recurso%20api%20gateway.png?csf=1&web=1&e=NJ0Rfc)

con el recurso /ride recién creado seleccionado, en el menú desplegable Acción , seleccione Crear método

Seleccione POST del nuevo menú desplegable que aparece, luego haga clic en la marca de verificación
Seleccione Función Lambda para el tipo de integración
 Marque la casilla para usar la integración de Lambda Proxy
Seleccione la región que está utilizando para Lambda Region
Ingrese el nombre de la función que creó en el módulo anterior, RequestUnicorn , para Lambda Function 
Elija Guardar . Tenga en cuenta que si recibe un error de que su función no existe, verifique que la región que seleccionó coincida con la que usó en el módulo anterior
Cuando se le solicite otorgar permiso a Amazon API Gateway para invocar su función, elija Aceptar

[integración función](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/integracion%20funcion%20lambda.png?csf=1&web=1&e=jFHLgt)

## api verificacion

[comprobacion lambda](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/comprobacion%20lambda.png?csf=1&web=1&e=sLmfad)

antes de hacer lo anterior tomar en cuenta la nota

### Nota: en este caso no aparecerá el WildRydes , ya que se debe crear primero la autorización para la solicitud de método esto lo hacemos en Autorizadores 

[autorizador metodo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/autorizador%20metodo.png?csf=1&web=1&e=MaCBdB)

Elija en la tarjeta Solicitud de método
Elija el icono de lápiz junto a Autorización
Seleccione el autorizador del grupo de usuarios de WildRydes Cognito de la lista desplegable y haga clic en el icono de marca de verificación

[autorizado solicitud metodo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/autorizado%20solicitud%20metodo.png?csf=1&web=1&e=ypbWFf)

En la lista desplegable Acciones, seleccione Implementar API
Seleccione [Nueva etapa] en la lista desplegable Etapa de implementación
Ingrese prod para el nombre de la etapa
Elija Implementar
Tenga en cuenta la URL de invocación . Lo utilizará en la siguiente sección

[prod](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/prod.png?csf=1&web=1&e=2Sw5DG)

Luego abra el archivo config.js en un editor de texto
Actualice la configuración de invoqueUrl bajo la clave api en el archivo config.js. Establezca el valor en la URL de invocación para la etapa de implementación que creó en la sección anterior

[invoqueUrl config](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/configuracion%20config.json%20URL.png?csf=1&web=1&e=ulQKIi)

luego de realizar lo anterior pasamos a realizar la Recomendación anteriormente mencionada de git (esto se debe hacer para subir los cambios del config invoke URL)

## Actualizacion
Actualizamos la versión de ArcGIS JS de 4.3 a 4.6 (las versiones más nuevas no funcionarán en este tutorial) en el archivo ride.html como:

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/413e6c41-ac04-471b-9fe0-5c825d8773a8)

Guarde el archivo modificado y envíelo a su repositorio de Git para que se implemente automáticamente en Amplify Console


Elige Solicitar Unicornio . Debería ver una notificación en la barra lateral derecha de que un unicornio está en camino y luego ver un ícono de unicornio volando hacia su ubicación de recogida

[validación unicornio](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/validacion%20unicornio%20.png?csf=1&web=1&e=S4iwdw)
