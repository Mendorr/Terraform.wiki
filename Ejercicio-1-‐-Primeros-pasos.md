# Ejercicio 1 - Primeros pasos
En esta actividad aprenderás los fundamentos de Terraform. La información que encontrarás se ha extraído de los tutoriales oficiales, te recomendamos que les eches un vistazo (Los vídeos duran menos de 20 min. en total) 

> https://developer.hashicorp.com/terraform/tutorials

**⚠️ AVISO**<br>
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

Puedes clonar el ejercicio desde el repositorio: 
> https://github.com/Mendorr/Terraform

Dentro de él se encuentra la carpeta **ejercicio-1_primeros-pasos** con la estructura:

```
ejercicio-1_primeros-pasos/    
├── root                     # Carpeta raíz para tus respuestas. Aquí puedes rellenar las plantillas 
└── solutions                # Solución final. Puedes consultar esta carpeta si te atascas
```

## 0. Estructura del proyecto
HashiCorp recomienda una estructura convencional para los proyectos de Terraform. Aunque ofrece mucha flexibilidad para proyectos empresariales.<br>
Su objetivo es simplificar el versionado y la gestión distribuida de infraestructura, en grandes equipos es importante tener un lenguaje común.

> https://developer.hashicorp.com/terraform/language/style#style-guide

Al final de la explicación deberás tener una estructura como la siguiente:

```hcl
/solutions
│
├─ main.tf              # Contiene la definición principal de recursos y módulos que forman la infraestructura.
├─ variables.tf         # Declara las variables de entrada para parametrizar la configuración (tipos, valores por defecto, validaciones).
├─ outputs.tf           # Define los valores que se expondrán al finalizar la ejecución, útiles para otros módulos o usuarios.
├─ providers.tf         # Configura los proveedores de Terraform (AWS, Azure, Docker, etc.) y sus credenciales.
├─ versions.tf          # Define las versiones mínimas/máximas de Terraform y de los proveedores requeridos.
├─ terraform.tfvars     # Archivo opcional donde se asignan valores a las variables definidas en variables.tf.
└─ ...                  # Se introducirán módulos en otro momento, cada uno en su propia carpeta dentro de modules/
```

❗ **.tf** es la extensión que utilizan los archivos escritos con HCL.

## 1. Proveedores 
Un ***provider*** es un servicio de infraestructura, como AWS, Azure, OCI, entre otros.
Cada proveedor tiene su propia CLI y forma de trabajar, pero Terraform unifica todo bajo un mismo lenguaje, ofreciendo una capa consistente para gestionarlos. Los proveedores pueden ser oficiales o creados por la comunidad, y **actualmente existen más de 1000 disponibles**.

Puedes consultar los proveedores disponibles desde: 
> https://registry.terraform.io/browse/providers

❗ Terraform unifica lenguaje pero no configuraciones. Los proveedores pueden tener atributos y sistemas diferentes, por ejemplo al configurar las credenciales. Es importante que tengas esto en cuenta y consultes la documentación sobre cada proveedor. En nuestro caso usaremos Docker, puedes conocer más desde:
> https://registry.terraform.io/providers/kreuzwerker/docker/latest

El archivo que contendrá las configuraciones para los proveedores se llama **providers.tf**, en un mismo proyecto puedes tener tantos como lo necesite tu arquitectura. <br>
Copia el siguiente contenido en tu archivo /root/providers.tf
> **main.tf**
```hcl
terraform              {
                            # Declaración de proveedores requeridos
  required_providers{
    docker= {
      source=            "kreuzwerker/docker"              # Ubicación del provider en el Terraform Registry
  version= "~> 3.0"                            # Se usará cualquier versión compatible con la 3.x
    }
  }
}

# Configuración del provider Docker
provider "docker"            {
                 # Este bloque se puede usar para parámetros adicionales si fuera necesario
       # En local, la configuración por defecto conecta con el Docker Engine local
}
```

💡 El código está mal formateado. HashiCorp recomienda un estilo uniforme. Puedes formatearlo con el CLI de Terraform, para ello situate en la carpeta raíz (Donde están todos los archivos) y ejecuta: 

```
terraform fmt
```

💡 Listo, ya tienes configurado el proveedor de Docker, ahora para comprobar que la configuración es correcta puedes ejecutar: 
```
terraform validate
```
## 2. Recursos 
> https://developer.hashicorp.com/terraform/language/resources

Un **recurso** (`resource`) en Terraform representa cualquier entidad que pueda ser creada y gestionada por un proveedor de infraestructura. Esto incluye, por ejemplo, instancias de máquinas virtuales, bases de datos, buckets de almacenamiento, imágenes de contenedor, redes y muchos otros servicios.

En el contexto de Docker, los recursos comunes son:

* **Imágenes**: contenedores que se pueden ejecutar.
* **Redes**: espacios de comunicación entre contenedores.
* **Volúmenes**: almacenamiento persistente para contenedores.

Cada recurso se identifica mediante un **nombre lógico** (`name`) y, cuando aplica, un **tag** o versión. Además, Terraform permite acceder a sus **atributos**, que proporcionan información detallada sobre el estado y la configuración de ese recurso.


> **main.tf**
```hcl 
resource "docker_container" "nginx" {
  name  = "tutorial-nginx"
  image = "nginx:latest"
  ports {
    internal = 80
    external = 8080
  }
}
```

💡 Ahora que has creado tu primer recurso ya estás listo para ejecutar terraform. Para descargar los proveedores y recursos puedes hacerlo con: 
```
terraform validate
terraform init
```
Seguidamente puedes visualizar el plan y aplicar cambios (Si todo está bien escribe **yes** en la terminal):
```
terraform plan
terraform apply
```

💡 Recuerda que para visualizar tus contenedores en Docker puedes ejecutar: 
```
docker ps
```

## 3. Variables 
Las variables, al igual que en cualquier otro lenguaje, sirven para almacenar información que podemos reutilizar.<br>
Pueden ser de 2 tipos: **input** o **output** y se almacenan en archivos dedicados (Normalmente variables.tf).<br>
Para definir variables crea un archivo en la raíz llamado variables.tf con el siguiente contenido:

> **variables.tf**
```hcl
variable "nginx_image" {
  type    = string
  default = "nginx:latest"
}

variable "nginx_port" {
  type    = number
  default = 8080
}
```

Dentro de los recursos se pueden usar con var.nombre.

```hcl
resource "docker_container" "nginx" {
  name  = "tutorial-nginx"
  image = var.nginx_image

  ports {
    internal = 80
    external = var.nginx_port
  }
}
```

💡 Vuelve a ejecutar validate y comprueba que todo se resuelve correctamente.
```
terraform validate
```

## 4. Módulos 
Normalmente tendremos configuraciones muy similares.<br>
En Docker por ejemplo es común utilizar el mismo setup para una base de datos como redis.<br>
Para reutilizar las configuraciones de terraform se hace uso de módulos. Un módulo encapsula una configuración y permite su reutilización.<br>
Para permitir la configuración del módulo se pueden crear parámetros de entrada a modo de variables.<br>

Para crear un módulo crea la carpeta ./modules/redis <br>
Dentro de la misma crea los archivos main.tf, output.tf y variables.tf. 

> **./main.tf (El de la raíz)**
```hcl
resource "docker_network" "tutorial_net" {
  name = "tutorial-network"
}

resource "docker_container" "nginx" {
  name  = "tutorial-nginx"
  image = var.nginx_image
  networks_advanced {
    name = docker_network.tutorial_net.name
  }
  ports {
    internal = 80
    external = var.nginx_port
  }
}
module "redis" {
  source        = "./modules/redis"
  name          = "tutorial-redis"
  image         = "redis:7.0"
  internal_port = 6379
  external_port = 6379
  network_name = docker_network.tutorial_net.name
}
```

> **./modules/redis/main.tf**
```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "3.6.2"
    }
  }
}
resource "docker_container" "redis" {
  name  = var.name
  image = var.image
  networks_advanced {
    name = var.network_name
  }
  ports {
    internal = var.internal_port
    external = var.external_port
  }
}
```

> **./modules/redis/variables.tf**
```hcl
variable "name" {}
variable "image" {}
variable "internal_port" { type = number }
variable "external_port" { type = number }
variable "network_name" {}
```

> **./modules/redis/outputs.tf**
```hcl
output "container_name" {
    value = docker_container.redis.name
}
```

💡 Tu configuración ha quedado lista, puedes ejecutar todas los comandos para probar la infraestructura: 
```
terraform validate
terraform init
terraform plan
terraform apply
docker ps
```
