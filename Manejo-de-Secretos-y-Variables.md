# Manejo de Secretos , Variables y Persistencia de Datos 
## Jerarquía de variables en Terraform
```
1. Variables de entorno (TF_VAR_*)
2. Archivo terraform.tfvars
3. Archivo terraform.tfvars.json
4. Archivos *.auto.tfvars
5. Valores por defecto en variables.tf
```

## Forma en la que se trabaja con variables
```terraform
variable "aws_region" {
  description = "Región de AWS donde se desplegará ECS"
  default     = "eu-west-1"
}
```
### **Versión 0.14 de Terraform**
En la versión 0.14 de Terraform, se introdujo un nuevo campo que se le puede incluir a la inicialización de variables: `sensitive`  
Este nuevo argumento es de tipo `booleano` y en el estado de `true`, dentro de una variable, indica al compilador que **NO** puede mostrar el valor de esa variable asociada en los outputs sobre la **CLI**.  
De esta manera, no puedes exponer hacia otros, valores de variables dedicadas al almacenamiento de claves secretas como API keys, Database configs, etc.  


## Manejo de Seguros
```terraform
variable "password" {
  default = "SuperSecret123!"
}
```
¿ SE DEBE DE HACER ASÍ ?  
❌ **NUNCA** se deben definir secretos de manera `harcodeada`, esto permite que todo el mundo de tu empresa, o externa a ella, pueda conocer tus claves secretas.

### Como evitar estos problemas
**Opción 1: Variables de Entorno**
```terraform
# En terminal
export TF_VAR_db_password="mi-secreto"
export TF_VAR_aws_access_key="AKIA..."
```

**Opción 2: Archivos de variables excluidos de GitHub**
```bash
# .gitignore
*.tfvars
secret.auto.tfvars
.terraform/
```

## Persistencia de Datos
Existen ocasiones en las que las empresas guardan información y datos sensibles de forma temporal, es decir, no quieren persistencia de cierto tipo de datos.  
Existe un atributo que se puede incluir a la definición de variables, llamado `ephemeral`. Es un atributo booleano como `sensitive`, que si se encuentra activo, es capaz de omitir en los ficheros de salida y planificación, los valores de las variables que lo tienen configurado.  
### Bloques `ephemeral`
También existen bloques `ephemeral`. Son parecidas a las variables, la diferencia es que declaran bloques temporales efímeros que solo existen en la ejecución|operación actual de Terraform. Terraform no almacena recursos efímeros en los ficheros de estado y planificación, permitiendo que manejen de forma flexible, datos sensibles y temporales, que no quieres que perduren en tu infraestructura mucho tiempo.

## Mejores prácticas sobre seguridad (HashiCorp Recommendations)
Si tu empresa almacena datos sensibles en tus ficheros de estado, es recomendable implementar nuevas medidas de seguridad para mantener tu estado de infraestructura seguro:
* Almacena tu estado en remoto
* Encriptas tus estados en reposo
* Implementa mecanismos de control de acceso para limitar quién tiene acceso a tus estados
* Utiliza logs de estado para controlar accesos de estado a largo plazo