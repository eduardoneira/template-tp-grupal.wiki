## Definiendo el workflow

Se utilizaron 2 branch principales, los cuales son:
### Master
Es la rama principal, se utiliza solo para productos listos para salir a produccion.

### Develop
También conocido como branch de integración, acá se unen los branchs secundarios creados. Al obtener un producto estable, esta se mergea con Master con un número de versión.

También se utilizaron branchs secundarios:
### Testing
Cada nuevo branch Testing se utiliza para la implementación de pruebas de nuevos diseños. Al lograr que el código cumpla con las reglas de cleancode, de Gradle, etc. se mergea con el branch Develop.