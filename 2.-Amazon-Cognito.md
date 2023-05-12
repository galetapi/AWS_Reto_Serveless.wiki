En este modulo, se creara un grupo de usuarios de Amazon Cognito para administrar las cuentas de sus usuarios 

![cognito](https://www.drupal.org/files/styles/grid-3-2x/public/project-images/553dbabbd287c26ca83aef42.jpg?itok=ruAqqobg)


Esta es la arquitectura a usar en el modulo de AWS

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/faa7b975-293a-43f8-b0d9-8f8a25a35c40)


# Implementacion

Nos dirigimos ala consola de AWS y buscamos AWS Cognito, una vez hay elija Crear grupo de usuarios

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/828e5c43-79bc-4121-8c21-620c1188c1b3)

en Configurar la experiencia de inicio de sesión ponemos 
la opción de grupo de usuarios de Cognito , seleccione Nombre de usuario. Mantenga los valores predeterminados para las demás configuraciones

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/8f4a4f2d-1ba4-4005-9e75-9bab0871af33)

en Configurar requisitos de seguridad ponemos
en política de contraseña colocamos Valores predeterminados de Cognito
y Sin MFA y mantener otras configuraciones como predeterminadas. Elija Siguiente

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/5aeb0dae-f6f1-4f01-81a2-28d213921f2f)

en Configurar la experiencia de registro , mantenga todo como predeterminado. Elija Siguiente.

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/5fc00563-071c-4433-a3f4-f4cf22deba54)

en Configurar el envío de mensajes , para Proveedor de correo electrónico,  confirme que Enviar correo electrónico con Amazon SES - Recomendado esté seleccionado. En el campo DE dirección de correo electrónico , seleccione una dirección de correo electrónico que haya verificado con Amazon SES

[Remitente Correo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/remitente%20correo%20SES.png?csf=1&web=1&e=1s6jeP)

En Integración de la aplicación, proporcione un nombre para su grupo de usuarios, como WildRydes. En Cliente de la aplicación inicial,  asigne al cliente de la aplicación un nombre como WildRydesWebApp y mantenga otras configuraciones como predeterminadas

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/de1c6fed-1007-4634-80bd-86e6b0771d8f)

En la página Revisar y crear , elija Crear grupo de usuarios.
y esperamos y aparecerá el grupo creado

[grupo cognito](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/grupo%20cognito.png?csf=1&web=1&e=eQSah4)

### Actualización configuración sitio web
El archivo /js/config.js contiene configuraciones para el ID del grupo de usuarios, el ID del cliente de la aplicación y la región. Actualice este archivo con la configuración del grupo de usuarios y la aplicación que creó en los pasos anteriores y vuelva a cargar el archivo en su depósito

nos dirigimos a config.js en un editor de texto de preferencia, y configuramos el archivo

[archivo config.json configurado](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/configuracion%20config.json.png?csf=1&web=1&e=t4dR7z)

luego de realizar lo anterior pasamos a realizar la Recomendación anteriormente mencionada de git (esto se debe hacer para subir los cambios del config)

vamos para nuestra url agregamos /register.html bajo el dominio de su sitio web, o elija Giddy Up! botón en la página de inicio de su sitio.


![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/04e311b8-b163-4d3a-a42c-7b8072979a62)

Complete el formulario de registro y elija Let's Ryde . Puede usar su propio correo electrónico o ingresar un correo electrónico falso. Asegúrese de elegir una contraseña que contenga al menos una letra mayúscula, un número y un carácter especial. No olvide la contraseña que ingresó para más tarde. Debería ver una alerta que confirma que su usuario ha sido creado.


Si usó una dirección de correo electrónico que usted controla, puede completar el proceso de verificación de la cuenta visitando /verify.html bajo el dominio de su sitio web e ingresando el código de verificación que se le envió por correo electrónico. Tenga en cuenta que el correo electrónico de verificación puede terminar en su carpeta de correo no deseado. Para implementaciones reales, recomendamos
 [configurar su grupo de usuarios para usar Amazon Simple Email Service](http://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pool-settings-message-customizations.html#cognito-user-pool-settings-ses-authorization-to-send-email) para enviar correos electrónicos desde un dominio de su propiedad. Usuario AWS SES 

[usuario ses](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/usuario%20ses.png?csf=1&web=1&e=uqD6Ic)

Si usó una dirección de correo electrónico ficticia, debe confirmar el usuario manualmente a través de la consola de Cognito.
Después desde la consola de AWS, haga clic en Servicios y luego seleccione Cognito
Elija Administrar sus grupos de usuarios
Seleccione el grupo de usuarios de WildRydes y haga clic en Usuarios y grupos en la barra de navegación izquierda
Debería ver un usuario correspondiente a la dirección de correo electrónico que envió a través de la página de registro. Elija ese nombre de usuario para ver la página de detalles del usuario
Elija Confirmar usuario para finalizar el proceso de creación de la cuenta

[confirmación usuario cognito](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/confirmacion%20usuario%20cognito.png?csf=1&web=1&e=gh2KIB)

Después de confirmar el nuevo usuario mediante la página /verify.html o la consola de Cognito, visite /signin.html e inicie sesión con la dirección de correo electrónico y la contraseña que ingresó durante el paso de registro

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/7859cfc4-f88e-4475-9e2a-da99b721f8ad)

y nos mostrara esta ventana 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/6f50bca4-aaa6-4db8-824b-8092b2df3535)

validación exitosa

[validación token](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/validacion%20token.png?csf=1&web=1&e=63uuRB)



