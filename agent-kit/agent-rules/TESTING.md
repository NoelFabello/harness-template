---
triggers: [test, pytest, fixture, mock, assert, evidence]
requires: [CORE]
see-also: [VALIDATION, PERSISTENCE]
---

# Estrategia de pruebas

Reglas para verificar, aislar y decidir qué cuenta como evidencia.

Cargar cuando: escribas o revises tests, o elijas cómo verificar un cambio. **Sáltalo si:** no escribes tests ni decides la evidencia de este cambio. Dentro del archivo: TEST-11 si no hay FastAPI.

## Reglas

### TEST-1 Prueba el comportamiento, no la implementación [OBLIGATORIO]

Comprueba lo que observa quien llama, no cómo el código resulta hacerlo. No pruebes interioridades del framework, la forma del SQL generado ni ayudantes privados a los que quien llama no llega.

### TEST-2 Los tests unitarios son deterministas y aislados [OBLIGATORIO]

Un test unitario no debe depender de internet pública, de una base de datos compartida, de un reloj real ni de un estado externo que cambia. Si depende, no es un test unitario.

### TEST-3 Mantén los fixtures al mínimo [RECOMENDADO]

Prefiere fixtures que fabrican los datos, o un montaje local pequeño, frente a fixtures enormes ya rellenos, si solo necesitas unos pocos registros.

### TEST-4 Los tests unitarios no abren la base de datos [OBLIGATORIO]

Un test unitario sustituye el acceso a SQLite por un mock en el límite de persistencia. No abre un archivo de base de datos ni una conexión real. No aplica a tests de nivel `integration` o `contract` de `plan.md` §3. La base se comprueba a mano cuando hay una pantalla que la usa.

```python
def test_lists_open_items(store):
    store.list_open.return_value = [Item(name="Uno")]
    result = list_open(store)
    assert [item.name for item in result] == ["Uno"]
```

### TEST-5 Haz mock en el límite, no en el medio [OBLIGATORIO]

Haz mock de servicios externos, como HTTP, colas o almacenamiento de objetos. El acceso a la base se sustituye en su límite, según **TEST-4**. No hagas mock de ayudantes privados a los que quien llama no llega. Ancla los mocks en la costura que es dueña de la llamada de entrada/salida:

```python
@patch("<pkg>.data.scraping.fetch_url")
def test_get_headlines(mock_fetch):
    mock_fetch.return_value = b"<h2>Title</h2>"
    ...
```

### TEST-6 Inyecta el tiempo cuando el tiempo importa [OBLIGATORIO]

El comportamiento que depende del tiempo debe recibir `now`, o una dependencia de reloj. No debe leer el reloj del sistema por dentro.

### TEST-7 Cubre los casos límite de las transformaciones [RECOMENDADO]

Casos habituales: entrada vacía, columnas clave todas a nulo, entrada de una sola fila, datos duplicados, valores idénticos y categorías inesperadas.

### TEST-8 Prueba las etapas del pipeline por separado cuando ayude [RECOMENDADO]

Las transformaciones grandes se creen mejor si cada etapa se puede verificar sola, además del flujo de punta a punta.

### TEST-9 Comprueba la idempotencia donde las escrituras pueden repetirse [RECOMENDADO]

Los upserts, los trabajos de sincronización, los manejadores de eventos y las tareas que se pueden reintentar deberían demostrar, en general, que ejecutarlos otra vez no duplica el estado ni corrompe el resultado.

### TEST-10 La evidencia sin un test formal debe ser explícita [RECOMENDADO]

Cuando un test automático formal no es práctico, cita evidencia concreta. Por ejemplo: un notebook guardado y vuelto a ejecutar, un ejemplo ejecutable, o notas de comportamiento antes y después con inputs and outputs concretas.

### TEST-11 Prueba las rutas FastAPI con TestClient [RECOMENDADO]

Sáltala si el proyecto no tiene FastAPI. Usa `fastapi.testclient.TestClient` contra la instancia de la app. Sustituye las dependencias de base de datos y de ajustes con `app.dependency_overrides[...]`. No modifiques por dentro los objetos del framework. Comprueba el código de estado, la forma de la respuesta y al menos un campo con sentido de negocio.

### TEST-12 Nombre y layout de los archivos de test [OBLIGATORIO]

Un módulo de test por cada módulo de código. Patrón del nombre: `tests/test_<pkg>_<path>_<module>.py`. Refleja el layout del paquete, para que la relación sea mecánica (por ejemplo, `<pkg>/data/scraping.py` → `tests/test_<pkg>_data_scraping.py`). Fixtures compartidos en `tests/conftest.py`. Ayudantes que solo usan los tests en `tests/utils.py`. Espejo del layout: **REPO-4** (`REPO_GUIDE.md`).

Los entornos de test cargan desde `.env.ci` vía `pytest-dotenv` / `pytest-env` (`env_files` en `pyproject.toml`). Sin credenciales reales.

## Antipatrones

- Tests que casi no comprueban nada.
- `assert result is not None` como única señal.
- Abrir SQLite dentro de un test unitario.
- Dejar la hora escrita dentro de la lógica y luego rodearla en los tests.
- Nombres de test como `test_function_works`, en lugar de nombres basados en el comportamiento.

## Excepciones del proyecto

Comandos de test: `AGENTS.md` de la raíz, §Comandos (`make test` por defecto). Política de tests propia del proyecto: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [VALIDATION](VALIDATION.md)
- [PERSISTENCE](PERSISTENCE.md)
