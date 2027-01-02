---
trigger: always_on
description: "Herramientas de automatización y productividad en Rust (en vez de Python) con biblioteca buscable obligatoria (tools/catalogo.json)."
---

# Regla: herramientas de apoyo en Rust y biblioteca buscable obligatoria

**Aplica a las herramientas nuevas que se creen para facilitar el trabajo en los proyectos (CLIs, validadores, empaquetadores, generadores, auditores).**

## 1. Buscar antes de crear

Antes de escribir cualquier herramienta nueva, consulta la biblioteca del proyecto (`tools/catalogo.json` o `npm run tools -- buscar <consulta>` / `cargo run --manifest-path tools/Cargo.toml -p biblioteca -- buscar <consulta>`) para comprobar si ya existe, dónde está y cómo se ejecuta. No dupliques herramientas.

## 2. Rust en lugar de Python

- Toda herramienta nueva que facilite el trabajo se escribe en **Rust** dentro de un workspace Cargo (`tools/<nombre>/`), prefiriendo `std` (sin dependencias externas innecesarias) para compilar rápido y mantener cero vulnerabilidades en `osv-scanner`.
- No crear scripts nuevos en Python (`*.py`) para herramientas de proyecto. En proyectos ya migrados (como `plugins`), `.githooks/pre-commit.local` y `biblioteca verificar` bloquean cualquier `.py` sin excepciones.
- Las piezas existentes del servidor central `mcp-ia` permanecen como legado hasta una migración dedicada de ese repositorio.

## 3. Biblioteca buscable obligatoria (`tools/catalogo.json`)

Cada herramienta debe quedar registrada en `tools/catalogo.json` en el mismo cambio en que se crea o modifica, con:

- `id`, `nombre`, `ruta`, `lenguaje` (`"Rust"`), `categoria`;
- `descripcion` (para qué sirve) y `cuando_usar` (cuándo recurrir a ella);
- `uso` (comando exacto) y `tags` (palabras clave en minúsculas para búsqueda).

## 4. Calidad mínima por herramienta

- Pruebas unitarias en Rust (`cargo test --manifest-path tools/Cargo.toml`).
- Cero advertencias en Clippy (`cargo clippy --manifest-path tools/Cargo.toml --all-targets -- -D warnings`).
- Verificación de catálogo en verde (`biblioteca verificar`: todas las rutas existen y ningún crate de `tools/` queda sin registrar).
