---
triggers: [pydantic, schema, validate, BaseModel, contract]
requires: [CORE]
see-also: [ARCHITECTURE, PERSISTENCE]
---

# Validación

Reglas sobre dónde va la validación y cómo separar las responsabilidades de los schemas.

Cargar cuando: definas o cambies schemas, o diseñes un contrato entre capas o entre etapas. **Sáltalo si:** no tocas validación de entrada ni contratos entre capas.

## Reglas

### VAL-1 Valida en los límites, no en el fondo [OBLIGATORIO]

Valida donde los datos cruzan un límite de confianza, de propiedad, de persistencia o de etapa. No valides una y otra vez datos que ya se demostró que son correctos, dentro del mismo ámbito de confianza.

### VAL-3 Separa los modelos de creación, actualización y respuesta [RECOMENDADO]

Usa schemas distintos cuando esos papeles tengan requisitos distintos. Evita un modelo cajón de sastre que debilita el contrato en silencio.

### VAL-4 Mantén puros los validadores [OBLIGATORIO]

Las funciones de validación no deben llamar a bases de datos, sistemas de archivos ni servicios remotos. Las comprobaciones que hacen entrada/salida van en la lógica de servicio.

### VAL-7 Usa la coerción solo si la conversión es intencionada [RECOMENDADO]

Si un schema coacciona valores, la conversión debe ser esperada, estar documentada y tener evidencia de que los valores no válidos siguen fallando con claridad.

### VAL-8 Valida antes de persistir [OBLIGATORIO]

No escribas en la base datos que aún no han cruzado un schema. Puntos de anclaje:

- Rutas de FastAPI: declara `response_model=...` (o un retorno tipado), para que la carga se valide y quede documentada.
- Escrituras: pasa instancias de Pydantic, no dicts en crudo.

### VAL-10 Modismos de Pydantic v2 [OBLIGATORIO]

- Usa `field_validator` para reglas de un solo campo. Usa `model_validator` para reglas entre campos. No metas lógica entre campos dentro de `field_validator`.
- Usa `Field(..., description=...)` en los campos que no son triviales. Alimenta la documentación OpenAPI y la revisión.
- Usa `model_dump()` / `model_dump_json()`. Los `.dict()` / `.json()` de la v1 están en desuso.

### VAL-11 Configuración con BaseSettings [OBLIGATORIO]

La configuración de la aplicación vive en `core/config/`, como subclase de `pydantic-settings.BaseSettings` (o un envoltorio del proyecto) con un `ENV_PREFIX` del paquete. Monta los valores derivados (DSN, rutas) con `@field_validator(..., mode="before"|"after")`, no en el código de negocio. Nunca leas `os.environ` directamente fuera de `core/config/`. Las credenciales cargan desde `.env` (git lo ignora) y desde `.env.ci` (solo fixtures de test: sin secretos reales). **SEC-1** (`SECURITY.md`) remite aquí para el trato de las credenciales.

## Antipatrones

- Reutilizar un solo schema para crear, actualizar y responder.
- Hacer entrada/salida dentro de los validadores.
- Repetir en la query una validación que ya hizo Pydantic.
- Activar la coerción solo para que un schema que falla acabe pasando.
- Llamar «internos» a unos datos después de que cruzaron un archivo, una API, una base de datos o un límite de etapa.

## Excepciones del proyecto

Política de schemas propia del proyecto: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [ARCHITECTURE](ARCHITECTURE.md)
- [PERSISTENCE](PERSISTENCE.md)
