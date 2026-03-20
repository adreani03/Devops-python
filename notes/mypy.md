# Uso de MyPy con Poetry

## Paso 1: Instalación

```bash
# Instalar mypy en el grupo de desarrollo
poetry add --group dev mypy

# (Opcional) Tipos para librerías comunes
poetry add --group dev types-python-dateutil types-requests
````

Para SQLAlchemy 2.0+:

```bash
poetry add "sqlalchemy[mypy]"
```

---

### Paso 2: Configuración en `pyproject.toml`

```toml
[tool.mypy]
mypy_path = "."
explicit_package_bases = true
namespace_packages = true
ignore_missing_imports = true
plugins = ["sqlalchemy.ext.mypy.plugin"]

disallow_untyped_defs = false
check_untyped_defs = true

exclude = [
    '\.venv',
    '\.git',
    '__pycache__',
]
```

---

### Paso 3: Reglas de Oro para el código

Para evitar conflictos y errores en MyPy:

* **Imports absolutos consistentes**
  Si usas `src` como raíz:

  * ✅ `from src.app.module import ...`
  * ❌ Mezclar con `from app.module import ...`

* **Evita importar desde `__init__`**

  * ❌ `from app.domain.__init__ import *`
  * ✅ `from app.domain import *`

---

### Paso 4: Ejecución de análisis

Analizar todo el proyecto:

```bash
poetry run mypy src
```

Analizar un paquete específico:

```bash
poetry run mypy -p src.app
```

---

### Paso 5: Manejo de errores persistentes

Ignorar errores específicos temporalmente:

```python
x = funcion_complicada()  # type: ignore[arg-type]
```

---

### TIP

Mostrar códigos de error para ignorarlos selectivamente:

```bash
poetry run mypy src --show-error-codes
```
