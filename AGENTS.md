# AGENTS.md — Metlabs Regulatory Index

Instrucciones para cualquier agente o persona que trabaje en este repositorio. `CLAUDE.md` importa este fichero.

## Qué es este repositorio

Dataset público (CC BY 4.0) con la evaluación regulatoria de 122 jurisdicciones para negocios de criptoactivos y tokenización. No es una aplicación: no hay build, servidor, dependencias que instalar ni suite de tests. La rama base es `main`.

El dato se genera en metlabs.io a partir de las guías. Este repositorio guarda una instantánea y publica las nuevas versiones en Zenodo, Hugging Face, Kaggle y las releases de GitHub.

| Ruta | Contenido |
|---|---|
| `data/` | Instantánea de la primera release, en CSV y JSON con los mismos registros |
| `huggingface/` | Ficha del dataset y copia idéntica del CSV |
| `kaggle/dataset-metadata.json` | Ficha del dataset en Kaggle |
| `datapackage.json` | Descriptor Data Package del CSV |
| `CITATION.cff`, `.zenodo.json` | Citación y metadatos para Zenodo |
| `scripts/publish_mirrors.py` | Publicación en Zenodo, Hugging Face y Kaggle |
| `.github/workflows/publish-mirrors.yml` | Ejecuta el script cada mes y crea la release |
| `.github/workflows/docs-hygiene.yml` | Comprueba la documentación y este scaffolding en cada PR |
| `docs/decisions/` | Decisiones técnicas (MADR 4.0) |

## Cómo se publica

1. El workflow se ejecuta el día 2 de cada mes, o a mano con `workflow_dispatch`.
2. El script descarga el CSV y el JSON vigentes de `https://metlabs.io/data/` a `out/`. No publica el contenido de `data/`.
3. Compara el MD5 del CSV con la última versión de Zenodo. Si coincide, termina sin publicar.
4. Si ha cambiado, publica una versión en Zenodo con DOI propio (CSV, JSON y el `README.md` de la raíz) y sube el CSV y el JSON a Hugging Face y Kaggle.
5. Escribe `out/published` y el workflow crea la release de GitHub.

## ⚠️ El script publica de verdad

**`scripts/publish_mirrors.py` no tiene modo dry-run.** Con credenciales en el entorno, ejecutarlo crea versiones públicas en tres plataformas, y un DOI publicado es permanente.

- No lo ejecutes para probar, ni en local ni en CI.
- No lances ni relances el workflow `Publish mirrors` sin petición expresa de una persona.
- No llames a mano a las API de escritura de Zenodo, Hugging Face o Kaggle, ni crees releases o tags.

## Verificación segura

Estos comandos solo leen el repositorio: no usan la red ni credenciales. Ejecútalos desde la raíz.

Sintaxis del script, sin ejecutarlo:

```bash
python3 -c "import ast; ast.parse(open('scripts/publish_mirrors.py', encoding='utf-8').read())"
```

JSON válido en datos y metadatos:

```bash
for f in data/*.json datapackage.json .zenodo.json kaggle/*.json; do python3 -m json.tool "$f" > /dev/null || echo "JSON no válido: $f"; done
```

Coherencia entre las copias del dataset (termina con error si algo no cuadra):

```bash
cmp data/blockchain-regulation-index.csv huggingface/blockchain-regulation-index.csv
python3 - <<'PY'
import csv, json
base = "data/blockchain-regulation-index"
rows = list(csv.DictReader(open(base + ".csv", encoding="utf-8", newline="")))
records = json.load(open(base + ".json", encoding="utf-8"))["records"]
as_text = [{k: "" if v is None else str(v) for k, v in r.items()} for r in records]
assert rows == as_text, "El CSV y el JSON no coinciden"
assert len({r["code"] for r in rows}) == len(rows), "Hay códigos repetidos"
print(f"OK: {len(rows)} jurisdicciones")
PY
```

## Límites operativos

- **Datos:** no edites valores a mano en `data/` ni en `huggingface/`. Las correcciones se hacen en metlabs.io.
- **Contrato público:** las columnas, sus valores admitidos y los nombres de los ficheros los usan terceros. Cambiarlos exige un ADR y actualizar `README.md`.
- **Metadatos repetidos:** nombre, licencia, DOI y recuentos aparecen en varios ficheros. Actualízalos juntos.
- **Secretos:** los tokens viven en los secretos de GitHub Actions. No los escribas en ficheros, registros ni PR.
- **Repositorio público:** no incluyas datos internos, de clientes ni notas de trabajo.
- **Git:** trabaja en una rama y abre una PR hacia `main`. No hagas push directo a `main` ni fusiones tu propia PR.

## Reglas por zona

Claude Code las carga solas según su `paths:`. Con otro agente, lee la que corresponda antes de editar:

| Si tocas… | Lee |
|---|---|
| `data/`, `huggingface/*.csv` | `.claude/rules/dataset.md` |
| `scripts/` | `.claude/rules/publish-script.md` |
| `README.md`, `LICENSE`, `datapackage.json`, `CITATION.cff`, `.zenodo.json`, `kaggle/`, `huggingface/README.md` | `.claude/rules/distribution-metadata.md` |
| `.github/workflows/` | `.claude/rules/workflows.md` |

Las skills compartidas están en `.claude/skills/`; `.agents/skills` es un symlink a esa carpeta. Edita siempre el original.

## Política de documentación y decisiones

Se aplica a cualquier agente (Claude Code, Codex, Cursor, etc.) y persona que trabaje en este repositorio.

- **Documentación viva en la misma PR:**
  - Si cambias columnas, ficheros, destinos de publicación, variables de entorno o el proceso de publicación, actualiza `README.md` en la misma PR. Nunca pongas valores reales de secretos.
  - Si tomas una decisión técnica duradera (esquema de datos, metodología, proveedor externo, licencia, seguridad o infraestructura), regístrala en `docs/decisions/NNNN-titulo.md` (MADR 4.0, 15–30 líneas) con la skill `record-decision` y añádela a `docs/decisions/README.md` en la misma PR.
- **Cero apuntes temporales de IA en Git:**
  - Prohibido commitear notas de sesión, planes temporales o auditorías sueltas: `STATE.md`, `PENDING.md`, `HANDOVER.md`, `ACTION-PLAN.md`, `FULL-AUDIT-REPORT.md`, `DEVIATIONS.md`, `AGENT-RULES.md`, `SCRATCH.md`, `AI-NOTES.md`.
  - En la raíz solo se admiten estos `.md`: `README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE.md`, `SECURITY.md`.
  - Para borradores usa `.scratch/` o ficheros `*.local.md`; ambos están en `.gitignore`.
- **Presupuesto de contexto:** `AGENTS.md` por debajo de 32.768 bytes UTF-8 y de 200 líneas; `CLAUDE.md` por debajo de 200 líneas y con `@AGENTS.md` en la línea 1.
- **Reglas con `paths:` vivas:** cada patrón de `.claude/rules/*.md` debe coincidir con al menos un fichero versionado. Escribe un patrón por línea, entre comillas y sin llaves `{a,b}`.

`docs-hygiene.yml` comprueba estos límites en cada PR hacia `main`.
