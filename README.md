# DevOps Python: Guías y Notas de Configuración

Este repositorio contiene una colección de guías detalladas y notas rápidas para configurar y optimizar entornos de desarrollo en Python utilizando las herramientas más modernas y eficientes de la industria.

## 🚀 Objetivo

Facilitar la configuración de proyectos Python robustos, asegurando la calidad del código, la gestión eficiente de dependencias y la automatización de tareas comunes de DevOps.

---

## 📁 Estructura del Proyecto

El contenido está organizado en dos secciones principales:

### 1. [Step-by-Step](./step-by-step/) (Tutoriales Detallados)

Guías exhaustivas diseñadas para llevarte de cero a cien en la configuración de cada herramienta.

* [**Poetry**](./step-by-step/poetry.md): Gestión de dependencias y entornos virtuales.
* [**Ruff**](./step-by-step/ruff.md): Linting y formateo ultrarrápido (reemplaza a Black, Flake8 e isort).
* [**Mypy**](./step-by-step/mypy.md): Comprobación estática de tipos para evitar errores en tiempo de ejecución.
* [**Testing**](./step-by-step/testing.md): Configuración de pruebas unitarias y de integración con Pytest y fixtures.

### 2. [Notes](./notes/) (Notas Rápidas)

Snippets de configuración, comandos frecuentes y "cheatsheets" para referencia rápida.

* [**Poetry Notes**](./notes/poetry.md): Comandos esenciales y configuración inicial.
* [**Ruff Notes**](./notes/ruff.md): Tips para autofix y organización de imports.
* [**Mypy Notes**](./notes/mypy.md): Configuración en `pyproject.toml` y manejo de errores específicos.

---

## 🛠️ Herramientas Cubiertas

| Herramienta | Función | Por qué usarla |
| :--- | :--- | :--- |
| **Poetry** | Gestión de Paquetes | Unifica la gestión de entornos y dependencias en un solo archivo (`pyproject.toml`). |
| **Ruff** | Linter & Formatter | Extremadamente rápido (escrito en Rust), centraliza múltiples herramientas de estilo. |
| **Mypy** | Static Typing | Añade seguridad al código detectando errores de lógica antes de la ejecución. |
| **Pytest** | Testing | El estándar para pruebas en Python, potente y fácil de extender. |

---

## 📖 Cómo empezar

Si estás configurando un proyecto desde cero, te recomendamos seguir el orden de los tutoriales en la carpeta `step-by-step`:

1. Comienza con **Poetry** para estructurar tu proyecto.
2. Configura **Ruff** para mantener un estilo de código limpio.
3. Implementa **Mypy** para asegurar la integridad de los tipos.
4. Finaliza con **Testing** para garantizar que todo funcione como se espera.

---
