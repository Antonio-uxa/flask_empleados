# Sistema de Gestión de Empleados

Aplicación web para gestionar empleados usando Flask y SQLite.

## Requisitos

- Python 3.7+
- Flask

## Instalación

1. **Clonar o descargar el proyecto**

2. **Instalar dependencias:**
```bash
pip install flask
```

3. **Inicializar la base de datos:**
```bash
python init_db.py
```

## Ejecución

Para ejecutar la aplicación:
```bash
python app.py
```

La aplicación estará disponible en `http://localhost:5000`

## Funcionalidades

- ✅ **Ver empleados:** Lista todos los empleados registrados
- ✅ **Agregar empleado:** Crear un nuevo empleado con nombre, cargo y salario
- ✅ **Editar empleado:** Actualizar información de un empleado existente
- ✅ **Eliminar empleado:** Borrar un empleado de la base de datos

## Estructura del proyecto

```
uwuw/
├── app.py              # Aplicación principal Flask
├── init_db.py          # Script para inicializar la base de datos
├── database.db         # Base de datos SQLite (se genera automáticamente)
├── static/
│   └── style.css       # Estilos CSS
└── templates/
    ├── layout.html     # Plantilla base
    ├── index.html      # Página principal (lista de empleados)
    ├── agregar.html    # Formulario para agregar empleado
    └── editar.html     # Formulario para editar empleado
```

## Tabla de empleados

La base de datos contiene una tabla `empleados` con los siguientes campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | INTEGER | Identificador único (autoincremental) |
| nombre | TEXT | Nombre del empleado |
| cargo | TEXT | Puesto de trabajo |
| salario | REAL | Salario mensual |

## Notas

- La base de datos se genera automáticamente al ejecutar `init_db.py`
- Los formularios tienen validación en el lado del cliente (campos requeridos)
- Al eliminar un empleado, se pide confirmación para evitar eliminaciones accidentales
