# Glosario

Un término canónico por concepto. La definición va en la columna de definición; código, schema e informes van en las columnas de identificador. No adivines: `desconocido — necesita confirmación`. Si una sección no aplica: `no aplica — motivo`. Quita las filas de relleno cuando haya términos reales. El comportamiento nuevo que aparezca al escribir va a la spec, no aquí.

Nombres de este proyecto (solo excepciones a Python, SQL o API):

## Términos

### Objetos

| Término | Definición | Identificador de código | Etiqueta de schema | Etiqueta visible | Alias a evitar | Notas |
|---|---|---|---|---|---|---|
| **<Object>** | Una frase. | `<snake_case>` | `<table.column>` | | | |

### Roles

| Término | Definición | Identificador de código | Etiqueta visible | Alias a evitar |
|---|---|---|---|---|
| **<Role>** | | `<snake_case>` | | |

### Estados y eventos

| Término | Tipo | Definición | Identificador de código | Etiqueta visible | Alias a evitar |
|---|---|---|---|---|---|
| **<State>** | Estado | Condición duradera. | `<enum_value>` | | |
| **<Event>** | Evento | Hecho que ocurrió. | `<event_name>` | | |

## Verbos

Solo acciones de negocio.

| Verbo | Definición | Actor | Objeto | Acción en código | Evento |
|---|---|---|---|---|---|
| **<Verb>** | | | | `<function_or_command>` | `<Event>` |

## Métricas

Métricas, segmentos, scores y etiquetas de dashboard.

| Término | Definición | Origen / fórmula | Alias en código / SQL | Etiqueta visible | Grano | Ventana | Unidad | Nulos |
|---|---|---|---|---|---|---|---|---|
| **<Metric>** | | | `<column_or_key>` | | | | | |

## Relaciones

| Desde | Hasta | Cardinalidad | Disparador / regla | Código / FK |
|---|---|---|---|---|
| **<Term A>** | **<Term B>** | 1:1 / 1:N / N:M | | |

## Legado

Solo cuando el identificador canónico no coincide con el código, el schema o los informes que ya existen.

| Término de dominio | Etiqueta heredada | Canónico | Notas |
|---|---|---|---|
| **<Term>** | `<old_name>` | `<canonical_identifier>` | |

## Ambigüedades

| Término | Problema | Recomendación | Estado |
|---|---|---|---|
| `<word>` | Se usa para **<A>** y para **<B>**. | | abierta |

## Preguntas abiertas

Bloqueante si afecta a requisitos, contratos, privacidad, AC o comportamiento visible.

| ID | Pregunta | Términos | ¿Bloquea? | Responsable |
|---|---|---|---|---|
| Q1 | | | sí / no | |
