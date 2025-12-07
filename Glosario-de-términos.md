# Glosario de Terraform

## Descripción
Documento de referencia rápida para conceptos esenciales de Terraform orientado a ejecución, lectura y mantenimiento de infraestructuras declarativas. Contenido directo sin narrativa pedagógica.

## Enlaces oficiales
Documentación principal: https://developer.hashicorp.com/terraform  
Especificación del lenguaje: https://developer.hashicorp.com/terraform/language 

---

## Términos

| Nombre | Descripción |
|--------|-------------|
| Terraform | Herramienta de infraestructura como código declarativa diseñada para construir, modificar y destruir recursos de múltiples proveedores mediante un grafo de dependencias.|
| Configuration | Conjunto de archivos `.tf` o `.tf.json` que definen la infraestructura deseada. |
| Provider | Componente que implementa creación, lectura, actualización y destrucción de recursos. Ejemplos: AWS, Azure, Google, Docker, Kubernetes. |
| Resource | Unidad mínima de infraestructura creada por un proveedor. Declaración que gestiona un objeto con ciclo de vida completo.
| Data Source | Bloque de solo lectura para obtener información externa o existente sin crear nada. |
| Module | Conjunto reutilizable de recursos. Permite composición estructurada y desacoplamiento. |
| Input Variable | Parámetro de entrada para configurar módulos o el root module. |
| Output | Valor expuesto por un módulo tras aplicar el plan. |
| State | Archivo que almacena el mapa entre configuración declarada y recursos reales. Clave para operaciones incrementales. |
| Backend | Mecanismo que controla cómo se almacena y gestiona el estado. Local o remoto. Ejemplos: local, S3, Consul. |
| Plan | Ejecución que determina acciones necesarias para alcanzar el estado deseado. No modifica nada. |
| Apply | Ejecución que materializa los cambios definidos por el plan en recursos reales. |
| Destroy | Elimina todos los recursos administrados en la configuración. |
| Lifecycle | Configuración adicional que define comportamientos de creación y destrucción. Ejemplos: `create_before_destroy`, `prevent_destroy`.
| Provisioners | Mecanismo para ejecutar scripts dentro de una máquina o recurso. Uso desaconsejado salvo casos límite. |
| Graph | Estructura interna de dependencias que determina el orden de aplicación. |
| Workspace | Aislamiento de estado dentro de una misma configuración. Útil para entornos básicos pero no recomendado para despliegues complejos. |
| Registry | Repositorio de módulos y proveedores. Principal: [registry terraform](https://registry.terraform.io/) |
| Output-sensitive Plan | Plan truncado para no mostrar valores sensibles definidos como `sensitive = true`. |
| Refresh | Proceso de actualizar el estado con información del proveedor sin cambiar recursos. |
| Imperative vs Declarative | Terraform opera en modo declarativo: se define el resultado deseado, no los pasos. |
| Drift | Desalineación entre estado y realidad por cambios manuales fuera de Terraform. |
| Dependency Lock File | Archivo `.terraform.lock.hcl` que fija versiones exactas de proveedores. |
| Targeting | Ejecución parcial con `-target`. Útil en emergencias, desaconsejado para operación normal. |
| Import | Asociación de recursos existentes a Terraform sin recrearlos. |
| Null Resource | Recurso sin representación real usado para lógica o ejecución con triggers. |
---
