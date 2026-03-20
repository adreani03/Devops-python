# Comprobación de Tipos con Mypy

`Mypy` es un verificador estático de tipos para Python que ayuda a detectar errores antes de ejecutar el código, obligándote a ser explícito con lo que esperas recibir y devolver en tus funciones.

## 1. Instalación

```bash
poetry add --group dev mypy
```

## 2. Configuración en `pyproject.toml`

Configura Mypy para que se adapte a tu proyecto:

```toml
[tool.mypy]
# Indica dónde buscar paquetes
mypy_path = "."
# Evita errores con librerías que no tienen tipos
ignore_missing_imports = true
# Sé estricto
strict = true
```

## 3. Uso en el código

Usa *type hints* en tus funciones:

```python
def procesar_usuario(id: int, nombre: str) -> bool:
    if id > 0:
        print(f"Hola {nombre}")
        return True
    return False
```

## 4. Ejecutar Mypy

```bash
poetry run mypy .
```

Si hay errores de tipos (ej. pasar un string a una función que espera un int), Mypy te lo indicará con el número de línea exacto.

## 5. Complementos (Plugins)

Si usas frameworks como SQLAlchemy o Pydantic, Mypy suele fallar sin plugins específicos:

```toml
[tool.mypy]
plugins = ["pydantic.mypy", "sqlalchemy.ext.mypy.plugin"]
```
