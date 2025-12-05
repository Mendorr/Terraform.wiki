# Buenas prácticas de Terraform

## Sigue una estructura de módulo estándar
* Inicia cada módulo con un archivo `main.tf`, en el que los recursos se ubican de forma predeterminada.
* En cada módulo, incluye un archivo `README.md` en formato Markdown. En el archivo `README.md`, incluye documentación básica sobre el módulo.
* Coloca los ejemplos en una carpeta `example/`, con un subdirectorio separado para cada ejemplo. Para cada ejemplo, incluye un archivo `README.md` detallado.
* Crea grupos lógicos de recursos con sus propios archivos y nombres descriptivos, como `network.tf`, `instances.tf` o `loadbalancer.tf`.


## Adopta una convención de nombres
* Asigna nombre a todos los objetos de configuración con guiones bajos para delimitar varias palabras. Esta práctica garantiza la coherencia con la convención de nombre para los tipos de recursos.  
👍 Recomendado:
  ```terraform
  resource "google_compute_instance" "web_server" {
    name = "web-server"
  }
  ```
  👎 Desaconsejado:
  ```terraform
  resource "google_compute_instance" "web-server" {
    name = "web-server"
  }
  ```  
* Haz que los nombres de recursos sean singulares.

## Expón los resultados
* Organizar todos los resultados en un archivo `output.tf`
* Proporciona descripciones significativas para todos los resultados.
* Documenta las descripciones de salida en el archivo `README.md`. Se puede generar documentación automática con la herramienta `terraform-docs`.

## Protege los recursos con estados
Para los recursos con estado, como las bases de datos, asegúrate de que la **protección contra la eliminación** esté habilitada. Por ejemplo:  
```terraform
resource "google_sql_database_instance" "main" {
  name = "primary-instance"
  settings {
    tier = "D0"
  }

  lifecycle {
    **prevent_destroy = true**
  }
}
```
## Usa _for_each_ para recursos iterados
Si deseas crear varias copias de un recurso según un recurso de entrada, usa el metaargumento `for_each`.

## Usa _count_ para valores condicionales
Para crear una instancia de un recurso de manera condicional, usa el metaargumento `count`. Por ejemplo:  
```terraform
variable "readers" {
  description = "..."
  type        = list
  default     = []
}

resource "resource_type" "reference_name" {
  // Do not create this resource if the list of readers is empty.
  count = length(var.readers) == 0 ? 0 : 1
  ...
}
```

## Usa el formato integrado
Todos los archivos de Terraform deben cumplir con los estándares de `terraform fmt`. Al aplicar este comando a un fichero, lo sobreescribe, formateando el contenido original a las convenciones de estilo sobre el lenguaje que define Terraform.