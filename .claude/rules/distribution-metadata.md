---
paths:
  - "datapackage.json"
  - "CITATION.cff"
  - ".zenodo.json"
  - "kaggle/*.json"
  - "huggingface/README.md"
  - "README.md"
  - "LICENSE"
---

# Metadatos de distribución y citación

- Nombre, licencia, DOI y recuentos se repiten en varios ficheros. Si cambia uno, busca el valor antiguo con `git grep` y actualiza todos en la misma PR.
- Los recuentos (122 jurisdicciones: 97 países y territorios, 23 estados de EE. UU. y 2 emiratos) deben coincidir con `data/`.
- El DOI público es `10.5281/zenodo.23873539` (todas las versiones). El `23873540` del workflow identifica un registro concreto: no lo uses para citar.
- La licencia es CC BY 4.0; cada plataforma la escribe a su manera (`CC-BY-4.0`, `cc-by-4.0`, `Attribution 4.0 International (CC BY 4.0)`). No unifiques esas grafías.
- `scripts/publish_mirrors.py` no lee `.zenodo.json`, `kaggle/dataset-metadata.json` ni `huggingface/README.md`. Cambiarlos aquí no actualiza las fichas publicadas: avisa en la PR de que hay que hacerlo aparte.
- El `README.md` de la raíz sí se sube a Zenodo en cada versión: es texto público, en inglés.
- El frontmatter de `huggingface/README.md` es configuración del dataset; `data_files` debe apuntar al CSV de esa carpeta.
