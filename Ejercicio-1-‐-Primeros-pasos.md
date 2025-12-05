# Ejercicio 1 - Primeros pasos
En esta actividad aprenderás las bases de Terraform. La información que encontrarás se ha extraído de los tutoriales oficiales, te recomendamos que les eches un vistazo (Los vídeos duran menos de 20 min. en total) 

> https://developer.hashicorp.com/terraform/tutorials

**AVISO!**
Para facilitar la práctica y debido a las limitaciones impuestas por otros servicios, vamos a utilizar **Docker** como proveedor. Si aún no lo has hecho puedes instalarlo como se explica en la web: 

> https://docs.docker.com/engine/install/

Aunque no sea un entorno de despliegue al estilo de AWS o Azure, los conceptos básicos son idénticos. 

## ¿Qué aprenderás? 
1. Conceptos básicos del lenguaje de Terraform. 
2. Crear tu primer **proyecto**.  
3. Usar el lenguaje **HCL** para crear infraestructura básica.
4. Usar los comandos más comunes del **CLI** de Terraform.
5. Consultar **documentación** oficial para resolver tus dudas. 

***

# Enunciado
En esta primer tutorial crearás un archivo de orquestación de Docker (Parecido a lo que harías en un docker-compose.yml).

Sigue los pasos que se indican y lee las explicaciones. El contenido 

## 1. Directorios
HashiCorp recomienda una estructura convencional para los proyectos de Terraform. Aunque ofrece mucha flexibilidad para proyectos empresariales.
Su objetivo es simplificar el versionado y la gestión distribuida de infraestructura, en grandes equipos es importante tener un lenguaje común.

> https://developer.hashicorp.com/terraform/language/style#style-guide

## 2. Proveedores

