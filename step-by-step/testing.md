# Pruebas con Pytest y Conftest

Este tutorial describe cómo configurar y realizar pruebas unitarias y de integración en un entorno Python utilizando Pytest.

## 1. Pytest (Pruebas unitarias)

`pytest` es el marco de trabajo estándar para pruebas en Python por su sencillez y potencia.

### Estructura de archivos

Mantén tus pruebas en un directorio llamado `tests/`. Los nombres de los archivos deben empezar con `test_`.

```text
tests/
├── __init__.py
├── test_modulo_ejemplo.py
└── conftest.py
```

### Ejemplo de prueba (`test_modulo_ejemplo.py`)

```python
import pytest

def suma(a, b):
    return a + b

def test_suma_basica():
    assert suma(1, 2) == 3

def test_suma_error():
    with pytest.raises(TypeError):
        suma(1, "2")
```

### Ejecutar las pruebas

```bash
# Ejecutar todas las pruebas
poetry run pytest

# Ver reporte de cobertura (si pytest-cov está instalado)
poetry run pytest --cov=src
```

## 2. Conftest (Fixtures y Configuración Compartida)

El archivo `conftest.py` permite definir configuraciones, fixtures y ganchos (hooks) que se comparten entre múltiples archivos de prueba.

### ¿Qué es una Fixture?

Una fixture es una función que prepara el entorno para una prueba (ej. crea una conexión a base de datos, inicializa un objeto).

### Ejemplo de `conftest.py`

```python
import pytest
import asyncio
from typing import AsyncGenerator

@pytest.fixture(scope="session")
def event_loop():
    """Configura el bucle de eventos para pruebas asíncronas."""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()

@pytest.fixture
def mock_data():
    """Fixture que devuelve datos de ejemplo para las pruebas."""
    return {"id": 1, "name": "Ejemplo"}
```

### Uso de Fixtures en Pruebas

Simplemente pasa el nombre de la fixture como argumento en tu función de prueba.

```python
def test_con_datos(mock_data):
    assert mock_data["name"] == "Ejemplo"
```

## 3. Pruebas Asíncronas

Si usas `asyncio`, instala `pytest-asyncio` y marca tus pruebas:

```python
import pytest

@pytest.mark.asyncio
async def test_async_func():
    result = await mi_funcion_asincrona()
    assert result is True
```
