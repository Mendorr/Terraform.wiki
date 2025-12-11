# Guión de sesión de Terraform

<img title="Terraform" src="https://github.com/Mendorr/Terraform/blob/main/assets/terraform-logo.png" alt="Terraform Logo" width="300" data-align="left">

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
  > 💡*Si no sabes tu arquitectura*:
  > Ve a **Configuración** > **Sistema** > **Acerca de** y comprueba el tipo de sistema.
- [x] **Git instalado**  
  Git será necesario para:
  
  * Descargar el repositorio del proyecto
  
  * Gestionar versiones de infraestructura
  
  * Clonar ejemplos o módulos externos, si fuera necesaro
    Puedes verificar su instalación ejecutando:
    
    ```bash
    git --version
    ```
  Si no lo tienes instalado, sigue los siguientes pasos:
    #### Windows  
    * Ve a la página oficial de Git: [Git Installer](https://git-scm.com/download/win)
    * Descarga el instalador correspondiente
    * Ejecuta el instalador y sigue los pasos:
        * Acepta la licencia
        * Selecciona las opciones por defecto
        * Asegúrate de que "**Git from the command line**" está seleccionado para poder usar Git desde CMD o Pweshell
        * Finaliza la instalación
    * Abre CMD o PowerShell y escribe:
      ```bash
      git --version
      ```
    Si te muestra la versión, Git se instaló correctamente.
    
    #### macOS
    * Abre la **Terminal**.
    * Escribe:
      ```bash
      git --version
      ```
      * Si Git no está instalado, macOS te sugiere instalar **Xcode Command Line Tools**
    * Acepta la instalación y espera a que se complete.
    * Comprueba la instalación con:
      ```bash
      git --version
      ``` 
    _Alternativa_: Puedes instalar Git con **Homebrew** si lo tienes:
    ```bash
    brew install git
    ```

    #### Linux(Ubuntu/Debian)
    * Abre la **Terminal**
    * Actualiza los repositorios:
      ```bash
      sudo apt update
      ```
    * Instala Git:
      ```bash
      sudo apt install git
      ```
    * Comprueba la instalación:
      ```bash
      git --version
      ```
    _Para otras distribuciones_:
    * Fedora: `sudo dnf install git`
    * Arch Linux: sudo pacman -S git
  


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
### Instalación en macOS

La instalación de Terraform para el sistema operativo de macOS se realiza en los siguientes 3 pasos:

1. Instalación de `Homebrew`, un sistema gestor de paquetes:  
   
   Copia el siguiente comando en tu terminal:
   
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   
   Una vez copiado y presionado `Enter ↵` , te pedirá la contraseña de `sudo`. Una vez se la proporciones, se debe pulsar nuevamente `Enter ↵` y tu gestor de paquetes estará listo.

2. Instalación de `hashicorp/tap`, repositorio relacionado con `Homebrew` para la instalación de paquetes:  

   Copia el siguiente comando en tu terminal:
   
   ```bash
   brew tap hashicorp/tap
   ```
   
    Con este comando ya tiene instalado el instalador de paquetes externo.

3. Instalación de `Terraform`:  
    
   Copia el siguiente comando en tu terminal:
   
   ```bash
   brew tap hashicorp/tap/terraform
   ```
   
   Terraform debe de estar ya instalado correctamente en tu equipo, comprobación con:
   
   ```bash
   terraform --version
   ```
### Instalación en Windows

A continuación se detallan los pasos para instalar Terraform en sistemas Windows de forma manual utilizando el fichero binario oficial.
<br>

1. ##### **Descargar el binario de Terraform**
   
   1. Accede a la página oficial de descargas:  
      [👉 Terraform Installer](https://developer.hashicorp.com/terraform/install)
   2. Desplázate hasta la sección **Windows**.
   3. Selecciona el archivo correspondiente a la arquitectura de tu equipo:
      * **AMD64** → Para la mayoría de equipos actuales con arquitectura AMD(64 bits)
      * 386 → Recomendada si no tienes arquitectura AMD.
   <br></br>
   > 💡*Si no sabes tu arquitectura*:
   > Ve a **Configuración** > **Sistema** > **Acerca de** y comprueba el tipo de sistema.
   

2. ##### **Descomprimir el archivo** `.zip`
   
   Una vez descargado el archivo:
   
   1. Localízalo en tu carpeta de descargas.
   2. Haz clic derecho → **Extraer todo**.
   3. Tras la extracción, se generará una carpeta que contiene un único archivo, además de la licencia asociada al software:
       `terraform.exe`  
      Este es Terraform en sí mismo, no requiere instalación adicional.
      <br></br>

3. ##### **Añadir Terraform al PATH**
   
   Una vez tenemos el fichero binario de Terraform, es conveniente registrarlo en el PATH de nuestros equipos para que podamos trabajar con este software desde la terminal.
   
   1. Mueve `terraform.exe` a una carpeta fija de tu sistema, por ejemplo:
      
           C:\Terraform\
   
   2. Añade dicha ruta al **PATH** del sistema:
      
      * En el navegador de Windows, incluir la palabra `entorno`  → Abrir `Editar las variables de entorno del sistema`.
      
      * Seleccionar la opción del menú, llamada `Variables de entorno...`.
      
      * En sección inferior, llamada **Variables del sistema**, buscar una que se llama `Path` → Realizar *doble clic* sobre ella.
      
      * Seleccionar la opción `Nuevo` e incluir la ruta `C:\Terraform\`.
      
      * Reiniciar la terminal si se tenía abierta durante este proceso e introducir el siguiente comando:
        
        ```bash
        terraform
        ```
        
         Si no salen errores, **se ha completado** el proceso de instalación de Terraform en tu equipo

> **Nota**: Si usas PowerShell, los comandos son los mismos. Asegúrate de ejecutarla como administrador si encuentras problemas de permisos.

### Instalación en Linux

A continuación se presentan los pasos para la instalación de Terraform en Linux.

#### **Via Package Manager**

1. Ubuntu | Debian
   
   ```bash
   wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
   sudo apt update && sudo apt install terraform
   ```

2. CentOS | RHEL
   
   ```bash
   sudo yum install -y yum-utils
   sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
   sudo yum -y install terraform
   ```

3. Fedora 41
   
   ```bash
   sudo dnf install -y dnf-plugins-core
   sudo dnf config-manager addrepo --from-repofile=https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
   sudo dnf -y install terraform
   ```

4. Fedora 42
   
   ```bash
   wget -O- https://rpm.releases.hashicorp.com/fedora/hashicorp.repo | sudo tee /etc/yum.repos.d/hashicorp.repo
   sudo yum list available | grep hashicorp
   sudo dnf -y install terraform
   ```

5. Amazon Linux
   
   ```bash
   sudo yum install -y yum-utils shadow-utils
   sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
   sudo yum install terraform
   ```

6. Homebrew
   
   ```bash
   brew tap hashicorp/tap
   brew install hashicorp/tap/terraform
   ```

#### **Via fichero binario**

Útil para sistemas operativos **FreeBSD**, **OpenBSD** y **Solaris**

1. Descarga el binario desde [terraform.io/downloads](https://www.terraform.io/downloads)
2. Descomprime: `unzip terraform_*.zip`
3. Mueve a PATH: `sudo mv terraform /usr/local/bin/`

## Extensiones para IDEs

Para agilizar el desarrollo y mejorar la experiencia al trabajar con Terraform, es muy recomendable instalar la extensión correspondiente en tu entorno de desarrollo. Estas extensiones aportan:

* **Resaltado de sintaxis** para el lenguaje HCL
* **Autocompletado** de código (recursos, data sources, argumentos)
* **Validación y formato** automático del código
* **Navegación** entre módulos y recursos
* **Atajos** para comandos comunes (`terraform init`, `plan`, `apply`)

---

### Visual Studio Code

1. Abre la pestaña **Extensiones** desde el icono de la barra lateral izquierda o con el atajo:
   - **Windows/Linux**: `Ctrl + Shift + X`
   - **macOS**: `Cmd + Shift + X`

2. En la barra de búsqueda, escribe **`Terraform`**

3. Instala la extensión oficial **`HashiCorp Terraform`** (publicada por HashiCorp)

4. **Reinicia VS Code** para que la extensión se active completamente

> **Nota**: Esta extensión también es válida para archivos de formato `.tfvars` y `.hcl`

---

### Entornos JetBrains (IntelliJ IDEA, PyCharm, GoLand, etc.)

1. Abre **Settings / Preferences**:
   - Menú: `File → Settings` (Windows/Linux)
   - Menú: `IntelliJ IDEA → Preferences` (macOS)
   - Atajo: `Ctrl + Alt + S` (Windows/Linux) / `Cmd + ,` (macOS)

2. Navega a la sección **Plugins**

3. Selecciona la pestaña **Marketplace**

4. Busca **`Terraform`** e instala el plugin oficial **`HashiCorp Terraform / HCL Language Support`**

5. Haz clic en **OK** y **reinicia el IDE** cuando se te solicite

---

### Eclipse (Consideraciones Importantes)

Actualmente, la instalación de soporte para Terraform en Eclipse no es directa:

1. Desde la barra de menú, ve a `Help → Eclipse Marketplace`

2. En el cuadro de búsqueda, intenta buscar **`Terraform`** o **`Terra Editor`**

3. Es probable que encuentres plugins como **`Terra Editor`** o menciones de **`Terra Architect`**, pero **están obsoletos o desmantelados** y su instalación puede fallar

#### Recomendación para la clase

Dada la complejidad y la naturaleza no oficial de las opciones actuales para Eclipse, **no recomendamos su uso para este taller introductorio**. Sugerimos utilizar **VS Code** o algún IDE de **JetBrains** para una experiencia fluida y sin contratiempos.

---

## 4. Tabla  y flujo de comandos básicos de Terraform

### 4.1. Tabla de comandos

| Comando              | Descripción                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `terraform init`     | Inicializa el directorio de trabajo y descarga proveedores                                                            |
| `terraform plan`     | Revisa tus archivos de configuración para identificar cualquier discrepancia o error antes de aplicar cualquier cambio |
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
