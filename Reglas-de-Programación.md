# Reglas generales
* Siempre usar getters y setters.

# Reglas para modelos

* Siempre se debe definir setters y getters para atributos de clase.
* Se debe poner siempre un comentario que indique los atributos de la clase con su tipo de dato y una breve descripción.
* Siempre heredar de la clase Model.
* El nombre del modelo siempre en singular.
* Agregar método estático de validación de campos que debe ser llamado antes de crear cada modelo.

# Reglas para controladores

* Nunca hacer echo desde los controladores.
* Siempre heredar de Controller.
* En cada controlador, es necesario especificar su dominio, para ello debe poner App\Http\Controllers
* Se requiere la clasificación y división de controladores por funcionalidades u objetos. Ejemplo: un controlador para el Producto, un controlador para el Usuario, un controlador para la Compra, un controlador para la página principal, etc.

# Reglas para vistas

* Los archivos deben tener extensión .blade.php.
* Nunca mezclar código PHP con código HTML.
* En las vistas es necesario utilizar las Plantillas Blade
* Si desea enviar algunos datos a las vistas, debe enviarlos en la matriz
* No está permitido abrir y cerrar php dentro de las vistas

# Reglas para migraciones

* El sistema Laravel Migrations debe utilizarse para realizar un seguimiento de la base de datos
* Nombres de tablas en bases de datos siempre en plural (modelos siempre en singular).

# Reglas para Rutas
* Toda ruta debe estar asociada a un método de algún controlador.
