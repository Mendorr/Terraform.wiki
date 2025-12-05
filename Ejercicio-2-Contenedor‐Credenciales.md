# Ejercicio 2 Contenedor-Credenciales

## Enunciado
Tu empresa está preparando el despliegue en contenedores Docker de una imagen oficial de nginx, ya que próximamente pondréis en producción la nueva página web corporativa y queréis validar previamente su funcionamiento en un entorno controlado.

El DevOps responsable de esta parte del proyecto se ha puesto enfermo y te han asignado temporalmente su trabajo. En la rama seguridad del repositorio encuentras una carpeta llamada contenedor-credenciales, donde se conserva el progreso del despliegue realizado con Terraform.

Sin embargo, descubres que el anterior responsable ha cometido varias malas prácticas relacionadas con la seguridad y ha dejado configuraciones inapropiadas en los ficheros.

Tu objetivo es identificar, corregir y justificar las mejoras necesarias para asegurar este despliegue.

## Objetivo 🎯
Encontrar en los ficheros de la carpeta `contenedor-credenciales` los puntos clave para resolver los problemas de seguridad.

## Recomendaciones 🤫
Antes de modificar el código realiza en la terminal, dentro de esa carpeta, la ejecución de `terraform init` para inicializar el proveedor de docker y `terraform plan` para identificar causas que llevan a problemas de seguridad.  
Además, ayúdate de `terraform plan` al finalizar las modificaciones para comprobar que tu infraestructura estará segura y salvarás a la empresa. 
