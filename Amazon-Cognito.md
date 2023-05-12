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




