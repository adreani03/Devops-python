# Configuración de Ruff (Linting y Formateo)

`Ruff` es un linter y formateador extremadamente rápido escrito en Rust que reemplaza a herramientas como Flake8, isort y Black.

## 1. Ventajas de Ruff

- 10 a 100 veces más rápido que otras herramientas.
- Una sola herramienta para linting (errores de código) y formateo (estilo).

## 2. Configuración en `pyproject.toml`

Añade la configuración de Ruff en el archivo `pyproject.toml`.

```toml
[tool.ruff]
# Longitud máxima de línea
line-length = 88
# Versión de Python objetivo
target-version = "py313"

[tool.ruff.lint]
# Reglas a activar
# E = error, F = pyflakes, I = isort, B = bugbear
select = ["E", "F", "I", "B", "U", "N"]
ignore = []

[tool.ruff.format]
# Usar comillas dobles (estilo Black)
quote-style = "double"
indent-style = "space"
```

## 3. Comandos Esenciales

### Analizar el código (Lint)

```bash
poetry run ruff check .
```

### Corregir errores automáticamente

```bash
poetry run ruff check . --fix
```

### Formatear el código

```bash
poetry run ruff format .
```

## 4. Integración con VS Code

Instala la extensión **Ruff** en VS Code para obtener correcciones instantáneas al guardar el archivo.
