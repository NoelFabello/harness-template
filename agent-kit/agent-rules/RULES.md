# Índice de reglas del agent

Reglas de ingeniería para el agent de código. Son la extensión del `AGENTS.md` de la raíz. Se cargan justo a tiempo, según [`DOCUMENTATION.md` §DOC-1](DOCUMENTATION.md).

**No cargues este archivo entero.** **Sáltalo si:** ya sabes el archivo dueño del tema y abres solo ese. Si no, usa **Archivos y disparadores de carga** y **Temas canónicos** para elegir uno.

## Convención de nombres

| Capa | Dónde | Patrón del nombre | Ejemplos |
|---|---|---|---|
| Mapa del agent | raíz del repositorio | `AGENTS.md` | Se carga siempre |
| Reglas del harness | `agent-kit/agent-rules/` | `SCREAMING_SNAKE.md` | `CORE.md`, `TESTING.md` |
| Docs del proyecto | `docs/`, carpetas de feature | minúsculas | `adr/`, `specs.md`, `changelog.md` |

`agent-kit/agent-rules/ARCHITECTURE.md` (contratos de capas del kit) no es lo mismo que `docs/adr/` (decisiones de estructura del proyecto).

## Archivos y disparadores de carga

| Archivo | Cuándo cargar | Prefijo |
|---|---|---|
| `CORE.md` | Siempre (también desde el arranque de `AGENTS.md`) | CORE-, COOP- |
| `DOCUMENTATION.md` | Leer, escribir o aplicar comprobaciones sobre `docs/` (DOC-1–DOC-10) | DOC- |
| `REPO_GUIDE.md` | Mapa del código por defecto, colocación, dirección de las dependencias | REPO- |
| `ARCHITECTURE.md` | Contratos de capas, límites tipados, imports circulares | ARCH- |
| `PYTHON.md` | Código Python | PY- |
| `PERSISTENCE.md` | SQL, queries, schema, conexión | PER- |
| `TESTING.md` | Tests y estrategia de verificación | TEST- |
| `VALIDATION.md` | Comprobaciones de entrada, contratos, trato de los fallos | VAL- |
| `SECURITY.md` | Autenticación, secretos, límites de confianza | SEC- |
| `OBSERVABILITY.md` | Logs, métricas, trazas | OBS- |

Ambigüedad y parar para aclarar: **COOP-1**, **COOP-2** (`CORE.md`). Excepciones del proyecto: `docs/docs-guide.md` §3 (única fuente). `## Excepciones del proyecto` en cada archivo de reglas solo apunta ahí.

Cuando varios archivos tocan el mismo tema, carga solo la **Regla principal** de la tabla de abajo. No cada referencia cruzada.

## Temas canónicos (carga al dueño, no todos los archivos)

| Tema | Regla principal | Archivo |
|---|---|---|
| Formas tipadas en los límites entre capas | ARCH-1 | ARCHITECTURE.md |
| Conexión, transacciones y queries | PER-4, PER-5, PER-6 | PERSISTENCE.md |
| Ajustes y credenciales | VAL-11 | VALIDATION.md |
| Datos personales y secretos en los logs | SEC-6 | SECURITY.md |
| Nombre y layout de los archivos de test | TEST-12 | TESTING.md |
| Dependencias reproducibles (uv.lock) | PY-7 | PYTHON.md |
| Orden de carga de los docs y comprobaciones | DOC-1, DOC-2 | DOCUMENTATION.md |
| Decisiones de estructura (ADR) | DOC-10 | DOCUMENTATION.md + `docs/adr/changelog.md` |

## Índice de identificadores

| ID | Resumen | Archivo |
|---|---|---|
| ARCH-1 | Cruza los límites con formas tipadas | ARCHITECTURE.md |
| ARCH-2 | Corrige los imports circulares en el diseño | ARCHITECTURE.md |
| ARCH-3 | Evita los cajones de sastre genéricos | ARCHITECTURE.md |
| COOP-1 | Para cuando la ambigüedad puede cambiar el resultado | CORE.md |
| COOP-2 | Deja escritas las suposiciones si sigues | CORE.md |
| COOP-3 | Separa lo ejecutado de lo escrito | CORE.md |
| CORE-1 | Prefiere lo correcto a lo ingenioso | CORE.md |
| CORE-2 | Haz explícitos los contratos de los límites | CORE.md |
| CORE-3 | Mantén los cambios pequeños y revisables | CORE.md |
| CORE-4 | Especifica antes de construir | CORE.md |
| CORE-5 | Respalda las afirmaciones con evidencia | CORE.md |
| CORE-6 | Nombra los atajos ligeros de forma explícita | CORE.md |
| CORE-7 | Prefiere utilidades compartidas a ayudantes de un solo uso | CORE.md |
| CORE-8 | Convierte los fallos repetidos en reglas durables | CORE.md |
| DOC-1 | Carga justo a tiempo | DOCUMENTATION.md |
| DOC-2 | Comprobaciones antes de implementar el grueso | DOCUMENTATION.md |
| DOC-3 | Actualiza en el sitio; crea cuando sea distinto | DOCUMENTATION.md |
| DOC-4 | Parte de los skeletons | DOCUMENTATION.md |
| DOC-5 | docs-guide.md manda en el proyecto | DOCUMENTATION.md |
| DOC-6 | Las excepciones no pueden contradecir en silencio | DOCUMENTATION.md |
| DOC-7 | Convención del changelog de la feature | DOCUMENTATION.md |
| DOC-8 | Reconcilia los docs con las diferencias; lista de cierre de sesión y de PR | DOCUMENTATION.md |
| DOC-10 | Decisiones de arquitectura en docs/adr/ | DOCUMENTATION.md |
| OBS-1 | Prefiere el registro estructurado | OBSERVABILITY.md |
| OBS-2 | Un logger por módulo (Loguru) | OBSERVABILITY.md |
| OBS-3 | Elige el nivel de log a propósito | OBSERVABILITY.md |
| OBS-4 | Registra contexto seguro bastante | OBSERVABILITY.md |
| OBS-5 | Nunca registres secretos ni datos personales (véase SEC-6) | OBSERVABILITY.md |
| OBS-6 | Registra los límites del flujo | OBSERVABILITY.md |
| OBS-7 | Muestra los fallos de validación en agregado | OBSERVABILITY.md |
| OBS-8 | Conserva el contexto de la excepción | OBSERVABILITY.md |
| OBS-9 | Usa métricas cuando el log no es la herramienta | OBSERVABILITY.md |
| OBS-10 | bind y contextualize de Loguru | OBSERVABILITY.md |
| PER-1 | Las tablas se declaran en SQL | PERSISTENCE.md |
| PER-2 | Columnas obligatorias explícitas | PERSISTENCE.md |
| PER-3 | Indexa los caminos de filtro y de join | PERSISTENCE.md |
| PER-4 | Abre la conexión en el borde | PERSISTENCE.md |
| PER-5 | Deja claro quién llama a `commit` | PERSISTENCE.md |
| PER-6 | Queries reutilizables en un solo sitio | PERSISTENCE.md |
| PER-7 | Un schema change es SQL explícito | PERSISTENCE.md |
| PER-10 | El CREATE y las queries van juntos | PERSISTENCE.md |
| PER-12 | SQLite es la base; los tests unitarios no la abren | PERSISTENCE.md |
| PY-1 | Evita Any salvo que sea inevitable | PYTHON.md |
| PY-2 | Efectos secundarios en los bordes | PYTHON.md |
| PY-3 | Elige los contenedores a propósito (véase ARCH-1) | PYTHON.md |
| PY-4 | Evita la asignación encadenada de pandas | PYTHON.md |
| PY-5 | Grano y forma del DataFrame obvios | PYTHON.md |
| PY-6 | Convenciones de pandas | PYTHON.md |
| PY-7 | Flujo de uv y de pre-commit | PYTHON.md |
| PY-8 | Sintaxis moderna de tipos | PYTHON.md |
| PY-9 | Ruff, ty, deptry | PYTHON.md |
| PY-10 | Docstrings al estilo Google | PYTHON.md |
| PY-11 | Cabeceras de licencia | PYTHON.md |
| PY-12 | Convenciones de visualización | PYTHON.md |
| PY-13 | Rutas FastAPI (conexión: PER-4) | PYTHON.md |
| PY-15 | Jerarquía de excepciones | PYTHON.md |
| PY-16 | Async/sync en FastAPI | PYTHON.md |
| REPO-1 | La carpeta de la feature es la unidad de alcance | REPO_GUIDE.md |
| REPO-2 | Capas del paquete y dirección de las dependencias | REPO_GUIDE.md |
| REPO-3 | La exploración se queda fuera del paquete | REPO_GUIDE.md |
| REPO-4 | Los tests reflejan el layout (véase TEST-12) | REPO_GUIDE.md |
| REPO-5 | Query antes de una carpeta nueva de primer nivel | REPO_GUIDE.md |
| REPO-6 | AGENTS.md anidado en repositorios con varios paquetes | REPO_GUIDE.md |
| SEC-1 | Nunca registres secretos en git (ajustes: VAL-11) | SECURITY.md |
| SEC-2 | Nunca construyas SQL con cadenas no fiables | SECURITY.md |
| SEC-3 | Nunca shell=True con entrada no fiable | SECURITY.md |
| SEC-4 | Nombra, aísla y reduce los datos personales | SECURITY.md |
| SEC-5 | Valida y acota la entrada externa | SECURITY.md |
| SEC-6 | Nunca registres secretos ni datos personales en los logs | SECURITY.md |
| SEC-7 | Trata los datos de terceros como no fiables | SECURITY.md |
| SEC-8 | Dependencias reproducibles (véase PY-7) | SECURITY.md |
| SEC-9 | Solo licencias permisivas | SECURITY.md |
| SEC-10 | Prefiere el mínimo privilegio | SECURITY.md |
| SEC-11 | Mantén seguras las salidas de los notebooks | SECURITY.md |
| TEST-1 | Prueba el comportamiento, no la implementación | TESTING.md |
| TEST-2 | Los tests unitarios son deterministas | TESTING.md |
| TEST-3 | Fixtures al mínimo | TESTING.md |
| TEST-4 | Los tests unitarios no abren la base | TESTING.md |
| TEST-5 | Mock en el límite | TESTING.md |
| TEST-6 | Inyecta el tiempo | TESTING.md |
| TEST-7 | Casos límite de las transformaciones | TESTING.md |
| TEST-8 | Etapas del pipeline por separado | TESTING.md |
| TEST-9 | Idempotencia donde las escrituras se repiten | TESTING.md |
| TEST-10 | La evidencia sin test formal es explícita | TESTING.md |
| TEST-11 | FastAPI vía TestClient | TESTING.md |
| TEST-12 | Nombre y layout de los archivos de test | TESTING.md |
| VAL-1 | Valida en los límites | VALIDATION.md |
| VAL-3 | Separa modelos de creación, actualización y respuesta | VALIDATION.md |
| VAL-4 | Validadores puros | VALIDATION.md |
| VAL-7 | Coerción solo si es intencionada | VALIDATION.md |
| VAL-8 | Valida antes de persistir | VALIDATION.md |
| VAL-10 | Modismos de Pydantic v2 | VALIDATION.md |
| VAL-11 | Configuración con BaseSettings | VALIDATION.md |
