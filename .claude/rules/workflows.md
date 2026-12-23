---
paths:
  - ".github/workflows/*.yml"
---

# Workflows de GitHub Actions

- `publish-mirrors.yml` publica de verdad: se ejecuta el día 2 de cada mes y también con `workflow_dispatch`. No lo lances ni lo relances (`gh workflow run`, `gh run rerun`) sin petición expresa de una persona.
- No añadas a `publish-mirrors.yml` disparadores `push` ni `pull_request`.
- `docs-hygiene.yml` se ejecuta en las PR hacia `main`, solo lee el repositorio y no usa secretos. Mantenlo así.
- Da a cada workflow los `permissions` mínimos. Solo la publicación necesita `contents: write`, para crear la release.
- Pasa los valores de `${{ github.* }}` a los scripts mediante `env:`, sin interpolarlos dentro de `run:`.
- Si cambias una comprobación de `docs-hygiene.yml`, pruébala en un clon temporal con un caso que pase y otro que falle.
