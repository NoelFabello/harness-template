---
triggers: [log, logger, metric, trace, monitor, alert, observability, instrumentation]
requires: [CORE]
see-also: [SECURITY, ARCHITECTURE]
---

# Observabilidad

Reglas para logs, visibilidad de los fallos y señales operativas seguras.

Cargar cuando: añadas instrumentación, definas dónde se ven los fallos o revises la visibilidad en ejecución. **Sáltalo si:** no añades ni cambias logs, métricas ni trazas.

## Reglas

### OBS-1 Prefiere el registro estructurado [OBLIGATORIO]

Usa campos estructurados en lugar de mensajes de log construidos como cadenas, siempre que puedas.

### OBS-2 Un logger por módulo [RECOMENDADO]

**Valor por defecto de la plantilla:** el logger compartido de **Loguru** que sale de `<pkg>.core`. No loggers improvisados ni `print()`:

```python
from <pkg>.core import logger

logger.info("Scraping started")
```

### OBS-3 Elige el nivel de log a propósito [OBLIGATORIO]

Un evento rutinario no debe ser un error. Un fallo real no debe esconderse en el nivel debug.

### OBS-4 Registra contexto seguro bastante para depurar después [OBLIGATORIO]

Incluye identificadores seguros, recuentos, tiempos, identificadores de ejecución y nombres de operación, donde ayuden a explicar qué pasó.

### OBS-5 Nunca registres secretos ni datos personales [OBLIGATORIO]

La regla que manda: **SEC-6** (`SECURITY.md`). Usa identificadores seguros, enmascarado u omisión.

### OBS-6 Registra los límites del flujo o del pipeline [RECOMENDADO]

En un trabajo por etapas, registra el inicio y el fin, o los recuentos de entrada y de salida, en el límite de cada etapa. Así el fallo se puede localizar.

### OBS-7 Muestra los fallos de validación en agregado [OBLIGATORIO]

Si fallan muchos registros, registra recuentos e identificadores seguros. No vuelques las cargas en crudo.

### OBS-8 Conserva el contexto de la excepción [OBLIGATORIO]

Registra las excepciones con la traza (`logger.exception(...)`). No sustituyas el fallo original por uno genérico. Si tragarte la excepción es a propósito, registra antes de seguir:

```python
try:
    do_thing(x)
except SomeError:
    logger.exception("do_thing failed")
```

### OBS-9 Usa métricas cuando el log no es la herramienta [RECOMENDADO]

Las señales repetitivas y de mucho volumen suelen ser contadores, histogramas o trazas, no logs ruidosos. Anota la biblioteca elegida en Excepciones del proyecto.

### OBS-10 Añade contexto con bind y contextualize de Loguru [RECOMENDADO]

Usa `logger.bind(...)` para enriquecer una llamada. Usa `logger.contextualize(...)` para un ámbito (petición, tarea, lote). No construyas el contexto pegando cadenas:

```python
with logger.contextualize(run_id=run_id, stage="scrape"):
    logger.info("Starting", count=len(items))
```

Evita meter a mano los mismos identificadores en cada mensaje.

## Antipatrones

- `print()` en lugar de registro estructurado.
- Logs construidos como cadenas, que pierden campos consultables.
- Registrar cuerpos de petición enteros o registros en crudo que pueden llevar datos sensibles.
- Logs INFO dentro de bucles que se ejecutan mucho.
- Registrar una excepción y luego tapar el fallo original.

## Excepciones del proyecto

Registro y métricas propios del proyecto: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [SECURITY](SECURITY.md)
- [ARCHITECTURE](ARCHITECTURE.md)
