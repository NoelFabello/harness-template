---
triggers: [secret, password, token, api key, credential, pii, gdpr, injection, vulnerability, dependency]
requires: [CORE]
see-also: [PERSISTENCE, OBSERVABILITY, VALIDATION]
---

# Seguridad y datos sensibles

Reglas para secretos, entrada no fiable, seguridad de las dependencias y trato de datos sensibles.

Cargar cuando: el código toque credenciales, configuración de entorno, entrada externa, API de terceros, dependencias o datos de usuarios. **Sáltalo si:** nunca. SEC-1 y SEC-6 aplican a cualquier diff. El resto de reglas, con más detalle cuando el cambio toca entrada externa, dependencias o datos de usuarios.

## Reglas

### SEC-1 Nunca registres secretos en git [OBLIGATORIO]

Los secretos, los tokens, las claves de API y las cadenas de conexión no deben aparecer en el código fuente, en notebooks, en fixtures ni en salidas registradas en git. Usa configuración respaldada por el entorno, o un gestor de secretos. Ajustes y credenciales: **VAL-11** (`VALIDATION.md`).

### SEC-2 Nunca construyas SQL con cadenas no fiables [OBLIGATORIO]

Usa parámetros enlazados para los valores no fiables. No interpoles entrada de quien usa el sistema dentro de SQL, de cláusulas `text()` ni de cadenas de query equivalentes.

### SEC-3 Nunca uses `shell=True` con entrada no fiable [OBLIGATORIO]

Prefiere listas de argumentos a cadenas de comando construidas para el shell, siempre que haya valores que controla quien usa el sistema.

### SEC-4 Nombra, aísla y reduce los datos personales [OBLIGATORIO]

Los campos sensibles deben ser explícitos en los schemas. Se accede a ellos solo cuando hacen falta. Se excluyen de los logs. Se evitan en salidas derivadas, salvo que haya una razón clara.

### SEC-5 Valida y acota la entrada externa [OBLIGATORIO]

La entrada externa debe validarse en el límite. Con límites de longitud, rangos, tamaños y valores permitidos. Véase **VAL-1**, **VAL-8** (`VALIDATION.md`).

### SEC-6 Nunca registres secretos ni datos personales en los logs [OBLIGATORIO]

Los logs deben usar identificadores seguros, y enmascarar u omitir lo sensible. **OBS-5** (`OBSERVABILITY.md`) remite aquí.

### SEC-7 Trata los datos de terceros como no fiables [OBLIGATORIO]

Nunca uses `eval`, `exec`, `yaml.load()` sin un cargador seguro, ni ninguna deserialización no fiable sobre datos externos. Forma y límites: **VAL-1**, **VAL-8** (`VALIDATION.md`).

### SEC-8 Haz reproducible la resolución de dependencias [OBLIGATORIO]

Registra `uv.lock` en git. Las actualizaciones sensibles para la seguridad se revisan a propósito. Flujo: **PY-7** (`PYTHON.md`). Las infracciones de `deptry` hay que resolverlas.

### SEC-9 Solo licencias permisivas [OBLIGATORIO]

**Valor por defecto de la plantilla:** solo licencias permisivas (MIT, Apache-2.0, BSD-*, ISC, MPL-2.0, PSF, Unlicense, Artistic). **Nada de GPL / AGPL / LGPL.** Las excepciones necesitan la aprobación de quien lidera el proyecto y `[tool.liccheck.authorized_packages]`. `make license-check` en el CI. Una política más estricta → `docs/docs-guide.md` §3.

### SEC-10 Prefiere el mínimo privilegio [RECOMENDADO]

Usa credenciales recortadas al acceso mínimo que hace falta. Evita credenciales compartidas que pueden hacerlo todo, si caben unas más estrechas.

### SEC-11 Mantén seguras las salidas de los notebooks [OBLIGATORIO]

Si un notebook muestra datos personales, secretos o identificadores que solo existen en producción, limpia las salidas antes de registrar el cambio en git.

## Antipatrones

- Dejar credenciales escritas en el código por comodidad.
- Registrar cargas enteras «para depurar».
- Construir SQL con interpolación de cadenas.
- Usar deserialización insegura sobre contenido de red o de archivo.
- Registrar en git fixtures con datos sensibles reales o realistas.

## Excepciones del proyecto

Controles de seguridad propios del proyecto: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [PERSISTENCE](PERSISTENCE.md)
- [OBSERVABILITY](OBSERVABILITY.md)
- [VALIDATION](VALIDATION.md)
