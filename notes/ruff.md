# Uso de Ruff con Poetry

## Paso 1: Instalar Ruff

```bash
poetry add ruff --group dev
```

## Revisar tu código

```bash
poetry run ruff check .
```

### Formatear tu código (estilo Black)

```bash
poetry run ruff format .
```

---

## TIPS: El poder de Ruff (Autofix e Imports)

Ruff no solo detecta errores, también los corrige automáticamente.

### Arreglar errores automáticamente

```bash
poetry run ruff check --fix
```

Corrige errores simples y elimina variables no utilizadas.

---

### Ordenar imports automáticamente

```bash
poetry run ruff check --select I --fix
```

Organiza todos los imports alfabéticamente y por grupos en segundos
