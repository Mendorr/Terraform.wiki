# Ejercicio 3 Datos Efímeros
## Enunciado
En este ejercicio se simula el comportamiento de datos y operaciones **efímeras** en Terraform. El objetivo es ejecutar una tarea temporal que utilice datos sensibles o generados dinámicamente sin que dichos valores **persistan en el estado** (`terraform.tfstate`) no queden registrados tras el proceso.  
Para ello se emplean variables sensibles, recursos aleatorios, un `null-resource` que se recrea en cada ejecución mediante triggers y un registro de auditorías sin información crítica.

## Objetivo 🎯
* Comprender cómo simular recursos y datos efímeros en Terraform.
* Ejecutar operaciones temporales que usen contraseñas o tokens sin almacenarlos permanentemente.
* Validar las limitaciones de Terraform respecto a la persistencia del estado y aplicar buenas prácticas para manejo seguro de secretos.

## Recomendaciones 🤫
* No almacenar datos sensibles en archivos, variables persistentes ni outputs visibles.
* Usar `sensitive = true` en variables que contengan contraseñas o claves.
* Registrar únicamente datos sensibles en logs o auditorías.
* Recordar que Terraform no está diseñado para procesos efímeros, por lo que se deben usar mecanismos de forma cuidadosa para evitar fugas de información.