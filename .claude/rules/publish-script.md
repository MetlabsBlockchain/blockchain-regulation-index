---
paths:
  - "scripts/**/*.py"
---

# Script de publicación

- **No ejecutes `scripts/publish_mirrors.py`.** No tiene modo dry-run: con credenciales, publica en Zenodo, Hugging Face y Kaggle. Un DOI publicado no se puede retirar por API.
- Verifica solo con análisis estático (`ast.parse`) o importando el módulo y sustituyendo `request`, `subprocess.run` y `download` por dobles. Importarlo es seguro: el trabajo está bajo `if __name__ == "__main__"`.
- Orden actual: descarga, Zenodo, Hugging Face, Kaggle y `out/published`. Zenodo decide si hay cambios comparando el MD5 del CSV; un cambio solo en el JSON no publica nada.
- Si falla Hugging Face o Kaggle después de publicar en Zenodo, repetir el script no lo arregla: Zenodo responde «sin cambios» y se salta el resto. Tenlo en cuenta al tocar el flujo o el manejo de errores.
- El script sube también el `README.md` de la raíz a Zenodo.
- Sin dependencias de Python: solo la biblioteca estándar. Kaggle se usa mediante su CLI, que instala el workflow.
- Credenciales solo por variables de entorno. No las imprimas ni las incluyas en mensajes de error.
