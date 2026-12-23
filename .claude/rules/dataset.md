---
paths:
  - "data/**"
  - "huggingface/*.csv"
---

# Datos del índice

- No corrijas valores a mano: el dato se genera en metlabs.io a partir de las guías. Una corrección se hace en origen; aquí solo hay una instantánea.
- `data/blockchain-regulation-index.csv` y `huggingface/blockchain-regulation-index.csv` son idénticos byte a byte. Si uno cambia, cambia el otro en la misma PR.
- El CSV y el JSON contienen los mismos registros, en el mismo orden y con las mismas columnas. Un valor vacío en el CSV es `null` en el JSON.
- Conserva el formato del CSV: UTF-8 sin BOM, saltos de línea CRLF (RFC 4180) y comillas solo donde hacen falta. Evita editores que normalicen los saltos de línea.
- `score`, `rank`, `gate` y `confidence` pueden estar vacíos a propósito. No los rellenes ni los cambies por `0`.
- `authorities` separa valores con `;`, no con comas.
- Renombrar, quitar o reordenar columnas, o cambiar sus valores admitidos, rompe a quien consume el dataset: requiere un ADR y actualizar la tabla de columnas de `README.md`.
- Tras cualquier cambio, ejecuta la comprobación de coherencia de `AGENTS.md`.
