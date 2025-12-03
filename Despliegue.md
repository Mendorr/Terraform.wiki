# Despliegue con Terraform: Estrategias y Patrones
## ¿Qué es el Despliegue en Terraform?
El despliegue (deployment) en Terraform se refiere al proceso completo de planificación, aplicación y gestionar cambios en la infraestructura. No es solo ejecutar `terraform apply`, sino todo el flujo de trabajo que garantiza cambios seguros, controlados y reversibles.

## Flujo de despliegue típico
```mermaid
graph TD;
Desarrollo-Local-->Repositorio-Git;
Repositorio-Git-->Pipeline-CI/CD;
Pipeline-CI/CD-->Aplicación-en-Entorno;
Aplicación-en-Entorno-->Validación; 
``` 
## Estrategias de Despliegue
1. **Despliegue Directo (Direct Deployement)**
La estrategia más simple: aplicar cambios directamente sobre la infraestructura existente.
**Ventajas**:
* Simple y rápido
* No requiere infraestructura adicional
**Desventajas**:
* Riesgo de downtime
* Difícil hacer rollback
* No apto para producción crítica

2. **Blue-Green Deployement**
Mantener dos entornos idénticos (Blue y Green). Solo uno está activo en producción cada momento.
```
FASE 1: Blue activo, Green inactivo
FASE 2: Desplegar nueva versión de Green
FASE 3: Cambiar tráfico de Blue a Green
FASE 4: Blue queda como backup para rollback
```
**Cómo implementarlo en Terraform**:
- BALANCEADORES DE CARGA
- CONTROLAR NOMBRES DE RECURSOS

## Patrones de Organización para Despliegue
1. **Workspaces por Entorno**
Usar workspaces de Terraform para separar entornos:
```
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod
```
2. **Directorios por Entorno**
Cada entorno tiene su propio directorio con configuración específica:
```
infra/
├── dev/
│   ├── main.tf
│   └── terraform.tfvars
├── staging/
│   ├── main.tf
│   └── terraform.tfvars
└── prod/
    ├── main.tf
    └── terraform.tfvars
```