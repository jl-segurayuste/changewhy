# Cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones según
[SemVer](https://semver.org/lang/es/). Cada versión publicada tiene su etiqueta `vX.Y.Z` y su
release en GitHub; desde la 0.1.6, también su paquete en PyPI. Las versiones anteriores a la
0.1.4 no tienen etiqueta: se publicaron solo en la rama principal.

## [Sin publicar]

## [0.1.7] — 2026-12-24

### Seguridad
- Las referencias se pasan a git detrás de `--end-of-options`, para que nunca se tomen como opciones.
  Es una segunda barrera: ya se validaban antes.

### Interno
- Descripción del paquete en PyPI igual que la del repositorio (más clara, sin «--»).
- CI: comprobación de tipos con mypy y cobertura mínima en todos los jobs de tests.

## [0.1.6] — 2026-12-02

### Añadido
- Publicado en PyPI: `pipx install changewhy` o `pip install changewhy`.
- Política de seguridad (`SECURITY.md`) con aviso privado de vulnerabilidades.

### Interno
- Licencia declarada en formato SPDX y CI con Python 3.15.
- El CI mide la cobertura de tests (ramas incluidas) y exige un mínimo; permisos mínimos del token.

## [0.1.5] — 2026-11-30

### Añadido
- Opción `--version`.

## [0.1.4] — 2026-11-30

### Añadido
- Captura de la salida en el README.

### Cambiado
- Si un check no se puede ejecutar, la salida es 2 (análisis incompleto) en vez de pasar por verde.

## 0.1.3 — 2026-11-04

### Añadido
- `dependency_diff` compara también los extras (`optional-dependencies`) de `pyproject.toml`.

### Cambiado
- Una ref inexistente o un check desconocido salen con código 2 en vez de generar un changelog
  falso.

## 0.1.2 — 2026-11-04

### Corregido
- Los ficheros con nombres no ASCII (tildes, eñes) se saltaban en silencio: git escapaba la ruta.
  Ahora se usa `core.quotePath=false`.

## 0.1.1 — 2026-11-04

### Cambiado
- `api_diff` distingue tres niveles: cambios solo de anotaciones (info), parámetros opcionales
  nuevos (low) y cambios incompatibles (medium: posicionales quitados o reordenados, valores por
  defecto perdidos, obligatorios nuevos, `*args`/`**kwargs` quitados). Antes cualquier diferencia
  de firma salía como posible cambio incompatible.

### Corregido
- Las dependencias se comparan por nombre canónico (PEP 503): un cambio de mayúsculas
  (`requests` → `Requests`) ya no sale como «eliminada + añadida» ni oculta un cambio de versión.

## 0.1.0 — 2026-07-27

### Añadido
- Primera versión: genera un changelog comparando dos refs de git: API pública de Python (por
  AST), dependencias declaradas y órdenes de la CLI añadidas, quitadas o redirigidas. Nunca
  ejecuta el código de ninguna de las dos refs.

[Sin publicar]: https://github.com/jl-segurayuste/changewhy/compare/v0.1.7...HEAD
[0.1.7]: https://github.com/jl-segurayuste/changewhy/releases/tag/v0.1.7
[0.1.6]: https://github.com/jl-segurayuste/changewhy/releases/tag/v0.1.6
[0.1.5]: https://github.com/jl-segurayuste/changewhy/releases/tag/v0.1.5
[0.1.4]: https://github.com/jl-segurayuste/changewhy/releases/tag/v0.1.4
