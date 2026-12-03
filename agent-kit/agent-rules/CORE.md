---
triggers: [always]
requires: []
see-also: [ARCHITECTURE, TESTING]
---

# Principios de ingeniería

Reglas universales para cualquier tarea no trivial.

Cargar cuando: siempre. **Sáltalo si:** nunca. Carga siempre.

La gravedad sigue RFC 2119:

- `[OBLIGATORIO]` exigido. Incumplirlo es un fallo.
- `[RECOMENDADO]` muy preferible. Si te desvías, justifica por qué.

`[PUEDE]` queda para una guía opcional, y solo si la regla de verdad se puede tomar o dejar. Si ninguna regla actual lo necesita, no lo introduzcas.

## Reglas

### CORE-1 Prefiere lo correcto a lo ingenioso [OBLIGATORIO]

Elige un comportamiento claro y explicable. No elijas uno compacto o sorprendente. No cambies mantenibilidad por optimización salvo que la necesidad esté demostrada.

```python
# good
def normalize_score(raw: float, lo: float, hi: float) -> float:
    if hi == lo:
        raise ValueError("range is zero")
    return (raw - lo) / (hi - lo)

# bad
normalize = lambda r, lo, hi: (r - lo) / (hi - lo)
```

### CORE-2 Haz explícitos los contratos de los límites [OBLIGATORIO]

Cada límite del sistema debe declarar la forma de la entrada y de la salida, y las suposiciones sobre los datos. Detalle: formas tipadas **ARCH-1** (`ARCHITECTURE.md`); dónde validar **VAL-1**, **VAL-8** (`VALIDATION.md`). No des por buenos nombres de columna, tipos ni cardinalidad solo porque los viste al explorar.

### CORE-3 Mantén los cambios pequeños y revisables [OBLIGATORIO]

Prefiere slices verticales pequeños. Cada uno entrega un comportamiento coherente a través de las capas que toca. No mezcles en el mismo cambio un cambio de comportamiento, una refactorización y docs que no vienen a cuento.

### CORE-4 Especifica antes de construir comportamiento no trivial [OBLIGATORIO]

Si el comportamiento es nuevo o no trivial, define qué cambia, por qué y cómo se acepta, antes de escribir código.

### CORE-5 Respalda las afirmaciones con evidencia [OBLIGATORIO]

Cada criterio de aceptación no trivial debe corresponder a una evidencia. Por ejemplo: un test que pasa, un ejemplo reproducible, un notebook guardado y vuelto a ejecutar, o una nota de comportamiento antes y después.

### CORE-6 Nombra los atajos ligeros de forma explícita [RECOMENDADO]

Un cambio de poco riesgo puede saltarse una salvaguarda solo si el salto está nombrado, justificado y respaldado por al menos una señal de verificación. Saltársela en silencio no es trabajo ligero.

### CORE-7 Prefiere utilidades compartidas a ayudantes de un solo uso [RECOMENDADO]

Reutiliza las utilidades y los patrones del proyecto antes de añadir un ayudante local que se usa una vez. Centraliza los invariantes de los que dependen el agent y las personas. Véase **ARCH-3** (`ARCHITECTURE.md`).

### CORE-8 Convierte los fallos repetidos en reglas durables [RECOMENDADO]

Si el mismo error ocurre dos veces, anota el arreglo en `docs/docs-guide.md` §3 o en el archivo de `agent-rules/` que toque. No lo dejes solo en el chat de la sesión. Véase **DOC-6** (`DOCUMENTATION.md`).

## Reglas de colaboración

### COOP-1 Para cuando la ambigüedad puede cambiar el resultado [OBLIGATORIO]

Para y aclara cuando la ambigüedad afecte al alcance, a las entradas o salidas esperadas, a las reglas de negocio, a los criterios de aceptación, a los contratos de datos o a los límites de privacidad y seguridad. No inventes reglas, umbrales ni schemas que falten.

### COOP-2 Deja escritas las suposiciones si sigues [OBLIGATORIO]

Si sigues con una suposición en lugar de preguntar, escríbela de forma explícita. En el plan, en la spec, en el PR o en las notas de avance.

```text
Assumption: "recent" means last 30 days. Reject this if the product rule uses a different window.
```

### COOP-3 Separa lo ejecutado de lo escrito [OBLIGATORIO]

Separa siempre:

- qué ejecutaste y qué pasó
- qué escribiste pero no ejecutaste
- qué intentaste ejecutar y no pudiste

No lo resumes todo como «hecho».

## Antipatrones

- Inventar reglas de negocio o umbrales que no están en la spec ni en el glosario.
- Añadir apaños «por ahora» sin nombrarlos como decisiones aplazadas.
- Tomar la ausencia de fallo como prueba de que es correcto.
- Decir que está terminado antes de que exista verificación.
- Mezclar alcance porque varios cambios parecen relacionados de lejos.

## Excepciones del proyecto

Restricciones propias del proyecto: `docs/docs-guide.md` §3 (única fuente). Comandos: `AGENTS.md` §Comandos (`make test`, `make lint`, …). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [ARCHITECTURE](ARCHITECTURE.md)
- [TESTING](TESTING.md)
