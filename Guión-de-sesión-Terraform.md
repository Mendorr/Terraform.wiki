# Guión de sesión de Terraform

<img title="Terraform" src="file:///C:/Users/Alfis/Downloads/terraform-hashicorp-logo-920x920-sue-v0-920x613.png" alt="Terraform Logo" width="300" data-align="left">

## 1. Descripción de la herramienta

### ¿Qué es Terraform?

Terraform es una herramienta de *Infraestructura como Código (IaC)*. Creada en 2014, esta tecnología ha ganado popularidad en la industria gracias a su capacidad para administrar múltiples proveedores de nube de manera unificada y sencilla. Este enfoque facilita significativamente la implementación rápida de proyectos, convirtiéndola en un pilar esencial en la práctica de la infraestructura como código.

La importancia de Terraform radica en su capacidad para simplificar y automatizar la gestión de infraestructuras complejas. Permite desplegar, modificar y eliminar componentes en la nube **con un solo clic**, independientemente de si trabajas con `Amazon Web Service (AWS)`, `Microsoft Azure`, o `Google Cloud`, entre otros. Esta flexibilidad ofrece a los desarrolladores la habilida de gestionar múltiples entornos de trabajo con eficiencia.

### ¿Por qué Terraform se ha convertido en el estándar de la industria?

* Unificación de **Proveedores en la Nube**: Antes de Terraform, era complicado administrar instancias de tu proyecto, desplegadas en diferentes **proveedores** en la nube. Ahora, es la única herramienta que permite manejar múltiples proveedores de manera eficaz.

* Lenguaje **Sencillo y Adapatativo**: Utiliza un lenguaje fácil de entender, lo que facilit su aprendizaje y rápida adopción por parte de los desarrolladores y administradores del sistema.

* **Escalabilidad y Flexibilidad**: Permite gestionar grandes volúmenes de infraestructura, adaptándose al crecimineto de las necesidades de las empresas y proyectos.

### Aprendizaje que se va a adquirir

* Automatización Completa: Posibilidad de automatizar la creación, modificación y eliminación de recursos en la nube, reduciendo los errores manuales y optimizando el tiempo de despliegue.

* Gestión Eficiente de Proyectos: Capacidad de gestionar grandes proyectos mediante scripts, lo que permite a los equipos dedicarse a tareas de mayor volúmen en lugar de trabajo repetitivo y manual.

* Lenguaje HCL (HashiCorp Configuration Language): Manejo adecuado del lenguaje que Terraform utiliza. Crucial para entender cómo definir infraestructuras de manera declarativa.

## 2. Requisitos previos

Para el desarrollo de la parte práctica en este proyecto, se debe de contar con el siguiente software instalado

1. Sistema operativo soportado (Windows, macOS, Linux)
2. Git instalado
3. Permisos de administrador
4. Acceso a internet
5. Instalación de Docker Desktop

## 3. Descarga e instalación de Terraform



## 4. Tabla  y flujo de comandos básicos de Terraform

### 4.1. Tabla de comandos

| Comando              | Descripción                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `terraform init`     | Inicializa el directorio de trabajo y descarga proveedores                                                            |
| `terraform plan`     | Revisa tus archivos de configuración para identificar cualquier discrepacia o error antes de aplicar cualquier cambio |
| `terraform apply`    | Ejecuta el plan e implementa la infraestructura                                                                       |
| `terraform destroy`  | Elimina todos los recursos gestionados                                                                                |
| `terraform fmt`      | Formatea el archivo `.tf` automáticamente                                                                             |
| `terraform validate` | Valida la sintaxis y la configuración                                                                                 |

### 4.2. Flujo de comandos

### Dentro de un fichero .tf

```mermaid
flowchart TB
        A((Fichero .tf abierto))
        B[/ Terraform init /]
        C[/ Terraform plan /]
        D[/ Terraform apply /]
        E[/ Supervisar recursos /]
        F[/ Terraform destroy /]
        F((Fin))

        A --> B --> C --> D --> E --> F

```

### En entorno empresarial

```mermaid
classDiagram
    Código HCL --|> Terraform CLI 
    Terraform CLI --|> Terraform Core
    Terraform Core --|> Proveedor AWS
    Terraform Core --|> Proveedor GCP
    Terraform Core --|> Proveedor Azure
    Terraform CLI : init
    Terraform CLI : plan
    Terraform CLI : apply
    Terraform CLI : doSomething()
    Proveedor AWS: Recursos
    Proveedor AWS : Instancias
    Proveedor AWS: Redes
    Proveedor AWS: Almacenamiento
    Proveedor AWS: doSomethin()
    Proveedor GCP: Recursos
    Proveedor GCP : Instancias
    Proveedor GCP: Redes
    Proveedor GCP: Almacenamiento
    Proveedor GCP: doSomethin()
    Proveedor Azure: Recursos
    Proveedor Azure : Instancias
    Proveedor Azure: Redes
    Proveedor Azure: Almacenamiento
    Proveedor Azure: doSomethin()


```
