---
name: record-decision
description: Registra una decisión técnica duradera (arquitectura, proveedor, esquema de datos, seguridad, contrato API o infraestructura) como ADR conciso en formato MADR 4.0 dentro de docs/decisions/NNNN-titulo.md, actualiza docs/decisions/README.md y marca superseded si reemplaza una decisión anterior. Úsala en lugar de crear ficheros .md sueltos o apuntes temporales en el repositorio.
---

# Registrar decisión técnica (MADR 4.0)

Convierte una decisión técnica del día a día en un ADR limpio y versionable en `docs/decisions/`, evitando acumular notas sueltas de IA en el repositorio.

## Cuándo usarla (y cuándo NO)

- **Úsala** para decisiones con coste de reversión: columnas o valores del dataset, versión de la metodología, destinos de publicación (Zenodo, Hugging Face, Kaggle), licencia o citación, gestión de credenciales, o lógica y calendario del workflow de publicación.
- **No la uses** para fixes triviales, cambios de copy, refactors locales sin cambio de contrato ni apuntes temporales de sesión (esos van a `.scratch/`, gitignoreado).

## Procedimiento

1. **Parte de `docs/decisions/`:** la plantilla es `docs/decisions/0000-template.md` y el índice, `docs/decisions/README.md` (tabla `| ID | Título | Estado | Fecha |`).
2. **Calcula el siguiente número** de 4 dígitos (`0001`, `0002`, …) a partir del mayor prefijo numérico existente (`0000` es la plantilla, no una decisión).
3. **Crea `docs/decisions/NNNN-titulo-en-kebab-case.md`** en formato **MADR 4.0 minimal** (15–30 líneas, sin relleno):

```markdown
---
status: accepted
date: YYYY-MM-DD
decision-makers: [quién decide]
---

# NNNN — Título corto de la decisión

## Contexto y problema
Qué problema o restricción obliga a decidir (2-4 líneas).

## Opciones consideradas
- **Opción A (elegida):** motivo principal.
- **Opción B (descartada):** por qué no encaja.

## Decisión
Qué se adopta exactamente y qué zonas del repo afecta.

## Consecuencias
- **Positivas:** beneficio concreto.
- **Negativas / trade-offs:** coste o restricción asumida.
```

4. **Si reemplaza una decisión anterior:**
   - No reescribas el contenido histórico del ADR antiguo.
   - Cambia únicamente su frontmatter a `status: superseded by NNNN` y enlaza el nuevo ADR.
   - En el nuevo ADR añade `supersedes: MMMM` en el frontmatter.
5. **Actualiza `docs/decisions/README.md`** añadiendo la nueva fila (y actualizando el estado de la fila reemplazada si aplica).
6. **Valida:** comprueba enlaces relativos, que el fichero tenga 15–30 líneas sin secretos ni datos internos sensibles de cliente, y que no se hayan creado `.md` sueltos fuera de `docs/decisions/`.
