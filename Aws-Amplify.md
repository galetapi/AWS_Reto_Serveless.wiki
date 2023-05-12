# Descripcion Arquitectura 

Este modulo ya vamos implementar el sitio web estático, con todo su contenido HTML,Javascript y otros archivos , que sera administardo por AWS Amplify.

![aws amplify](https://miro.medium.com/max/306/1*bMJmG3rEtmXP_LS-wYA8NQ.png)


Esta es la arquitectura a usar en el modulo de AWS 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/a6856758-5f8a-4089-a3e5-900335fafe45)

# Implementación

## Region 

Lo primero que se debe tener para la ejecución de este laboratorio se necesita una cuenta, una vez ya con esto pasamos a la consola de inicio de aws y nos ubicamos en la region de preferencia o asignada. 

[Region Asignada](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/region.png?csf=1&web=1&e=QpIiMF)

## Repositorio

Nos dirigimos ala consola de AWS y buscamos AWS CodeCommit, una vez hay creamos nuestro repositorio

[Repositorio Creado](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Repo%20CodeCommit.png?csf=1&web=1&e=u3ti5o)

## Clonar repositorio

Pasamos a clonar el repositorio arriba a nuestro local 

### Nota: 
se debe tener git instalado en la maquina o entorno de trabajo

[Repositorio Clonado](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/repo%20clone.png?csf=1&web=1&e=LeYv5u)

### Nota: 
Se debe crear el usuario IAM con permisos de AWSCodeCommitPowerUser para permitir el clonado en el entorno local

[IAM CodeCommit](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Credenciales%20IAM%20CodeCommit.png?csf=1&web=1&e=CNXbgK)

## Información o Data Repositorio

Luego pasamos a obtener el contenido de nuestro sitio web, esto extrayendo la información de un bucket S3 de acceso publico y agregar el contenido
a nuestro repositorio, recuerda ubicarte dentro de la carpeta wildrydes-site

[Informacion extraida del s3](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/extracion%20de%20info%20s3.png?csf=1&web=1&e=PFAfVc)

agregamos la información al árbol de trabajo

[Data al árbol de trabajo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/agregar%20info%20s3%20al%20arbol%20de%20trabajo.png?csf=1&web=1&e=8W2eBr)

Hacemos un commit o etiqueta de descripción (esto para tener un comentario o descripción vale la redundancia sobre el detalle o modificación de lo que se realizo )

[Commit primera version info al repo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Commit%20primera%20version%20se%20subio%20info%20al%20repo.png?csf=1&web=1&e=Ec0MPv)

### Importante: 
si te aparece un mensaje de error como el siguiente al generar el commit, es lo mencionado en la nota se debe crear.

[Error commit](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/identificacion%20Repositorio%20.png?csf=1&web=1&e=5jLbee)

### Nota: 
al hacer el commit nos va pedir identificación, en este caso pasamos el usuario creado anteriormente y los comandos git

[Identificador Repo](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/identificacion%20Repositorio%20.png?csf=1&web=1&e=UCJwek)

ya con lo anterior subimos la información a nuestro repositorio remoto

[Info subida](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/Info%20subida%20repo%20remoto.png?csf=1&web=1&e=1hVHC8)

### Recomendación: Recordar los pasos de git anteriormente mencionados ya que se usaran para pasos posteriores. 


## AWS Amplify

Nos dirigimos al servicio aws amplify damos click en nueva aplicación y seleccionamos alojar aplicación web 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/898568ea-af0a-4a6c-bdfa-f120b5a89f28)

luego seleccionamos AWS CodeCommit y damos continuar 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/554fad75-613a-4605-9165-1953895aeb36)

pasamos a seleccionar el repositorio y damos siguiente

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/724fce2c-4322-46a7-acd7-7fbe88723a8a)

dejamos los valores predeterminados, y seleccionamos la casilla Permitir que AWS Amplify implemente automáticamente todos los archivos alojados en el directorio raíz de su proyecto y seleccione Siguiente

damos una revision y guardar e implemetar, esperamos unos minutos 

[despliegue-aws](https://xpertgroup1-my.sharepoint.com/:i:/r/personal/daniel_galeano_xpertgroup_co/Documents/aws-imgs/despliegue%20de%20codigo.png?csf=1&web=1&e=c4SpZI)

aplicativo desplegado 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/3604feea-3615-4249-8293-e82ef51fab46)

Luego para efectos de prueba nos dirigimos a nuestro archivo index.html (puede utilizar el editor de su preferencia para modificar el archivo) y cambiamos el titulo
![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/b13abc22-59af-4f56-a729-44c1d2183d75)

por el titulo

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/bae1f466-208f-4c58-8fb6-733e8fa07814)


luego hacemos de la recomendación anteriormente mencionada de git (esto se debe hacer para subir los cambios)
y abrimos otra vez la pestaña del navegador y el titulo cambio 

![image](https://github.com/galetapi/AWS_Reto_Serveless/assets/60171234/3e3af389-e02e-4e85-b81b-6164736ee014)


