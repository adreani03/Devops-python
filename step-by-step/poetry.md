# Gestión de dependencias con Poetry

`Poetry` es la herramienta moderna para gestionar proyectos en Python, permitiendo el manejo de dependencias, entornos virtuales y empaquetamiento de forma unificada.

## 1. Instalación de Poetry

Sigue las instrucciones en [python-poetry.org](https://python-poetry.org/docs/#installation).

## 2. Inicializar un Proyecto

Si ya tienes un proyecto, ejecuta:

```bash
poetry init
```

Para uno nuevo:

```bash
poetry new mi-proyecto
```

## 3. Configuración en `pyproject.toml`

Este es el archivo principal. Un ejemplo básico es:

```toml
[tool.poetry]
name = "mi-proyecto"
version = "0.1.0"
description = "Descripción breve"
authors = ["Tu Nombre <correo@ejemplo.com>"]
package-mode = false  # Útil para aplicaciones que no se publicarán en PyPI

[tool.poetry.dependencies]
python = ">=3.13"
fastapi = "^0.109.0"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0.0"
ruff = "^0.2.0"
```

## 4. Comandos Esenciales

### Instalar dependencias

Crea el entorno virtual e instala todo lo definido en `pyproject.toml`.

```bash
poetry install
```

### Añadir dependencias

```bash
# Dependencia de producción
poetry add requests

# Dependencia de desarrollo
poetry add --group dev pytest
```

### Ejecutar comandos en el entorno

```bash
poetry run python main.py
```

### Entrar al entorno virtual (shell)

```bash
poetry shell
```

## 5. El archivo `poetry.lock`

**No lo edites manualmente.** Este archivo bloquea las versiones exactas instaladas. Siempre debe subirse al control de versiones (Git) para asegurar que todos los desarrolladores tengan el mismo entorno.
