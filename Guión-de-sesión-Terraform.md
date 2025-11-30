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

Antes de comenzar con la instalación de Terraform, es necesario asegurarse de que el entorno de trabajo cumple con los siguientes requisitos. Esto garantizará que la herramienta funcione correctamente y que se pueda completar la parte práctica del proyecto sin incidencias.
- [x] **Sistema operativo compatible**
  Terraform es compatible con los principales **sistemas operativos**:
  
  * Windows (10/11)
  
  * macOS
  
  * Linux nativo y distribucione basadas en Debian, RedHat, Arch, etc.
  
  Asegúrate de conocer tu arquitectura (x86_64 o ARM), ya que la descarga puede variar.
- [x] **Git instalado**
  Git será necesario para:
  
  * Descargar el repositorio del proyecto
  
  * Gestionar versiones de infraestructura
  
  * Clonar ejemplos o módulos externos, si fuera necesaro
    Puedes verificar su instalación ejecutando:
    
    ```bash
    git --version
    ```

- [x] **Permisos de administrador**
  En algunos sistemas, la instalación y configuración de Terraform requieren permisos de superusuario (administrador), especialmente cuando:
  
  * Se modifican variables de entorno.
  
  * Se añaden binarios al PATH.
  
  * Se gestionan componentes del sistema.

- [x] **Docker Desktop**
  Terraform se integrará en el proyecto con el **proveedor Docker**, por lo que es importante tener **Docker Desktop** instalado y funcionando.
  Verifique que Docker funciona:

  ```bash
  docker --version
  ```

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
