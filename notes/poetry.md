# Guía básica de Poetry

## Paso 1: Instalación Global

Instala Poetry desde PowerShell y agrégalo a las variables de entorno:

```bash
pip install poetry
```

## Verifica la instalación

poetry --version

## Paso 2: Configuración Inicial (Solo una vez)

Para que el entorno virtual se cree dentro del proyecto (y VS Code lo detecte fácilmente):

poetry config virtualenvs.in-project true

## Paso 3: Iniciar un Proyecto

### 🔹 Proyecto NUEVO

mkdir mi-proyecto
cd mi-proyecto
poetry init

### 🔹 Proyecto EXISTENTE (sin Poetry)

1. Entra a la carpeta del proyecto

2. Ejecuta:

poetry init

1. Luego, en el archivo `pyproject.toml`, agrega:

package-mode = false

_(debajo de `authors`)_

## Paso 4: Crear el Entorno e Instalar dependencias

poetry install

Esto crea la carpeta `.venv` dentro del proyecto.

## Paso 5: Gestión de Dependencias

### ➕ Agregar una librería (ej: pandas)

poetry add pandas

### ➕ Agregar dependencias de desarrollo (ej: ruff, pytest)

poetry add ruff pytest --group dev

### ➖ Eliminar una librería

poetry remove pandas

## Paso 6: Activar el Entorno (PowerShell)

poetry env activate

Luego ejecuta la ruta que te devuelva (copiar y pegar):

. "C:\Users\...\tu-proyecto\.venv\Scripts\activate.ps1"

## Paso 7: Ejecución Directa (sin activar entorno)

Puedes ejecutar scripts sin activar el entorno:

poetry run python src/app/main.py

## Paso 8: Actualizar dependencias

poetry update

Actualiza las librerías respetando los rangos definidos en `pyproject.toml`.

Ver dependencias desactualizadas:

poetry show --outdated
