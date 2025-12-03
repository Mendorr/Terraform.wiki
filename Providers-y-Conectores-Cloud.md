# Providers y Conectores Cloud
## ¿Qué son los Providers (proveedores)?
Los proveedores son **plugins** que Terraform usa para interactuar con APIs de diferentes servicios (cloud, SaaS, on-premise).  

Cada proveedor añade un conjunto de tipos de recursos y/o fuentes de datos que Terraform puede utilizar.  
Todos los tipos de recursos son implementados por un proveedor ; sin proveedores, Terraform no podría interactuar y controlar ningún tipo de infraestructura.  

Casi todos los proveedores configuran una plataforma específica de infraestructura (cloud o self-hosted). Los proveedores pueden ofrecer también herramientas locales que ayudan a la generación de tareas sobre los recursos que disponen y nos proveen, como por ejemplo generación de números aleatorios para nombre únicos.

## ¿Cómo usar los Providers?
Los proveedores son lanzados y distribuidos de forma independiente y tienen sus propios números de versiones. En producción se recomienda implementar restricciones en la configuración de los proveedores, para que cuando se despliegue, no utilicen la última versión disponible, sino la versión aplicada en su restricción interna. De esta manera, las dependencias asociadas a la configuración del proveedor son funcionales a la versión lanzada y no quedan obsoletas o incompatibles por las últimas versiones.

## Providers Comunes y Sus Usos
| Provider | Servicios Principales | Casos de Uso |
|----------|-----------------------|--------------|
| AWS | EC2,S3,RDS,VPC,Lambda | Infraestructura web, microservicios |
| Azure | VMs, SQL Database | Aplicaciones enterprise, .NET apps |
| GCP | Compute Engines, Cloud Storage | Machine Learning |
| Kubernetes | Pods, Services, Deployement | Orquestación de contenedores |
| Docker | Contenedores, Imagenes, Redes | Desarrollo local, CI/CD |
| Vault | Secretos, Políticas, Autentificación | Gestión centralizada de secretos |
| GitHub | Repos, Teams, Webhooks | Infraestructura como código en repos |
