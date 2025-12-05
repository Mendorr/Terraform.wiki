# Ejercicio 1 - Primeros pasos
En esta actividad aprenderás los fundamentos de Terraform. La información que encontrarás se ha extraído de los tutoriales oficiales, te recomendamos que les eches un vistazo (Los vídeos duran menos de 20 min. en total) 

> https://developer.hashicorp.com/terraform/tutorials

**AVISO!**<br>
Para facilitar la práctica y debido a las limitaciones impuestas por otros servicios, vamos a utilizar **Docker** como proveedor. Si aún no lo has hecho puedes instalarlo como se explica en la web: 

> https://docs.docker.com/engine/install/

Aunque no sea un entorno de despliegue al estilo de AWS o Azure, los conceptos son idénticos. 

## ¿Qué aprenderás? 
1. Conceptos básicos del lenguaje de Terraform. 
2. Crear tu primer **proyecto**.  
3. Usar el lenguaje **HCL** para crear infraestructura básica.
4. Usar los comandos más comunes del **CLI** de Terraform.
5. Consultar **documentación** oficial para resolver tus dudas. 

***

# Enunciado
En esta primer tutorial crearás un archivo de orquestación de Docker (Parecido a lo que harías en un docker-compose.yml). <br>
Sigue los pasos que se indican, lee las explicaciones y completa los objetivos.

## 0. Preparación
Puedes clonar el ejercicio desde el repositorio: 
> https://github.com/Mendorr/Terraform

Dentro de él se encuentra la carpeta **ejercicio-1_primeros-pasos** con la estructura:

```
ejercicio-1_primeros-pasos/    
├── root                     # Carpeta raíz para tus respuestas. Aquí puedes rellenar las plantillas 
└── solutions                # Solución final. Puedes consultar esta carpeta si te atascas
```

## 1. Estructura del proyecto
HashiCorp recomienda una estructura convencional para los proyectos de Terraform. Aunque ofrece mucha flexibilidad para proyectos empresariales.<br>
Su objetivo es simplificar el versionado y la gestión distribuida de infraestructura, en grandes equipos es importante tener un lenguaje común.

> https://developer.hashicorp.com/terraform/language/style#style-guide

```hcl
/root
│
├─ main.tf              # Contiene la definición principal de recursos y módulos que forman la infraestructura.
├─ variables.tf         # Declara las variables de entrada para parametrizar la configuración (tipos, valores por defecto, validaciones).
├─ outputs.tf           # Define los valores que se expondrán al finalizar la ejecución, útiles para otros módulos o usuarios.
├─ providers.tf         # Configura los proveedores de Terraform (AWS, Azure, Docker, etc.) y sus credenciales.
├─ versions.tf          # Define las versiones mínimas/máximas de Terraform y de los proveedores requeridos.
├─ terraform.tfvars     # Archivo opcional donde se asignan valores a las variables definidas en variables.tf.
└─ ...                  # Se introducirán módulos en otro momento, cada uno en su propia carpeta dentro de modules/
```

## 2. Proveedores

