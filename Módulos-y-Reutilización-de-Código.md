# Módulos y Reutilización de Código

## ¿Qué son los módulos?
Los módulos en Terraform son **contenedores reutilizables** de recursos de Terraform que permiten organizar y empaquetar configuraciones para su uso repetido.  

A continuación se presenta la estructura básica de un módulo
```
mi-modulo/
├── main.tf
├── variables.tf
└── outputs.tf
```
También es común que se incluyan los siguientes ficheros en un módulo
```
- providers.tf
- iam.tf
- task_definition.tf
```

## Tipos de Módulos
| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Módulo Local** | Módulo dentro del mismo proyecto | `module "vpc" { surce = "./modules/vpc" }` |
| **Módulo Git** | Módulos en repositorio Git | `source = "git::https://github.com/org/modules.git"` |
| **Módulo Registry** | Módulos públicos del Terraform Registry | `source = "terraform-aws-modules/vpc/aws"`|
| **Módulo S3** | Módulos almacenados en buckets de cloud | `source = "s3::https://s3.amazonaws.com/bucket/module.zip"`|

## Estructura de un Módulo Básico completo
```terraform
# main.tf
rovider "aws" {
  region = var.aws_region
}

resource "aws_ecs_cluster" "main" {
  name = "microservices_cluster"
}

# variables.tf
variable "services" {
  description = "Lista de microservicios a desplegar"
  type = list(object({
    name = string
    container_port = number
    cpu = number
    memory = number
    image = string
    desired_count = number // Numero de instancias a lanzar
    depends_on = string // De quien depende para su lanzamiento
  }))
  default = [ {
    name = "app"
    container_port = 8080
    cpu = 512
    memory = 1024
    image = "123456789012.dkr.ecr.eu-west-1.amazonaws.com/app:latest"
    desired_count = 2
    depends_on = "default"
  } ]
}

# outputs.tf
output "ecs_services" {
    value = {for s in aws_ecs_service.service : s.name => s.id}
}
```

## Mejores Prácticas con Módulos
1. **Principio DRY (Don't Repeat Yourself)**: Reutiliza código para configuraciones comunes
2. **Versiones semánticas**: Usa versiones específicas en módulos remotos
3. **Documentación obligatoria**: Cada módulo debe contener su documentación independiente.
4. **Testing**: Implementar pruebas para módulos concretos.
5. **Composición sobre herencia**: Módulos pequeños específicos > Módulos monolíticos dependientes de otros. 