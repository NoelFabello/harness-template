---
triggers: [sqlite, sql, query, schema, database, connection, transaction]
requires: [CORE]
see-also: [ARCHITECTURE, VALIDATION, TESTING]
---

# Persistencia

Reglas para el SQL, dónde van las queries, quién abre la conexión y cómo cambia el schema.

Cargar cuando: escribas queries, cambies tablas o abras la base de datos. **Sáltalo si:** el proyecto no persiste datos o el cambio no toca SQL.

## Reglas

### PER-1 Las tablas se declaran en SQL [OBLIGATORIO]

La forma de una tabla vive en SQL (`CREATE TABLE` y los cambios posteriores). No la declares con una clase de Python. Las reglas de negocio no viven dentro de esas sentencias.

### PER-2 Declara explícitas las columnas obligatorias [OBLIGATORIO]

Si una columna es obligatoria, declárala `NOT NULL` en el SQL. No te fíes de un valor por defecto en Python que deja pasar datos malos.

### PER-3 Indexa los filtros y los joins reales [RECOMENDADO]

Las columnas que se usan a menudo en cláusulas `WHERE`, `ORDER BY` o `JOIN` deberían indexarse a propósito.

### PER-4 Abre la conexión en el borde y pásala hacia dentro [OBLIGATORIO]

Abrir la conexión toca en el borde del flujo: la ruta o el script de primer nivel. Quien ejecuta el SQL la recibe de forma explícita. No abre otra conexión por dentro. Rutas de FastAPI: **PY-13** (`PYTHON.md`).

### PER-5 Deja claro quién llama a `commit` [OBLIGATORIO]

Los caminos de solo lectura no deben hacer `commit`. Las escrituras de varios pasos deben compartir una transacción clara.

### PER-6 Las queries reutilizables tienen un solo sitio [RECOMENDADO]

Si una query la usa más de un llamador, dale un módulo de persistencia. No la copies en varias rutas.

### PER-7 Cada schema change es SQL explícito [OBLIGATORIO]

Ningún schema change está completo sin el SQL que lo describe. Ese SQL se puede revisar aparte. No uses una herramienta que genere el cambio por ti.

### PER-10 Al añadir una tabla, el CREATE y las queries van juntos [OBLIGATORIO]

Añadir una tabla exige dos cambios coordinados. Si falta uno, es un fallo silencioso:

1. El `CREATE TABLE` y sus índices, en el SQL del schema.
2. Las queries que leen o escriben esa tabla, en el módulo de persistencia.

### PER-12 SQLite es la base de datos [RECOMENDADO]

La plantilla guarda los datos en SQLite. Si el proyecto usa otro motor, anótalo en `docs/docs-guide.md` §3. Los tests unitarios no abren esa base. Véase **TEST-4** (`TESTING.md`).

## Antipatrones

- Reglas de negocio escritas dentro del SQL porque «los datos ya están ahí».
- Abrir la conexión a escondidas dentro de un ayudante.
- Hacer `commit` dentro de funciones de lectura.
- Duplicar la misma query en varias rutas.
- Cambiar un schema ya aplicado en silencio, en lugar de un SQL nuevo y revisable.
- Construir la respuesta de la API leyendo filas sin elegir los campos.

## Excepciones del proyecto

Reglas propias de SQL o de transacciones: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [ARCHITECTURE](ARCHITECTURE.md)
- [VALIDATION](VALIDATION.md)
- [TESTING](TESTING.md)
