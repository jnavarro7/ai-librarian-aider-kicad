# ai-librarian-aider-kicad

AI librarian for KiCad symbol generation using local LLMs.

Convert datasheet PDFs to Markdown, extract pinout information, and generate KiCad symbols.

## Requirements

- Python 3.x (≥3.8 recommended)
- Ollama installed locally (`brew install ollama` or `winget install ollama`)
- An Ollama model pulled and running (`ollama run llama3` or your preferred model)
- Local Ollama server: `ollama serve`

## Prerequisites Checklist

Before using this tool, ensure:
1. Python is installed (`python --version`)
2. Ollama is installed and accessible
3. An LLM model is pulled (`ollama list`)
4. Ollama server is running (`ollama serve` in one terminal)

## Setup Virtual Environment

```bash
# Make setup script executable (one-time)
chmod +x setup_venv.sh

# Run with optional env name (default: .venv)
./setup_venv.sh [optional-env-name]

# Activate the environment
source .venv/bin/activate

# Verify installed packages
pip list
```

### Custom Environment Folder

Use a different virtual environment:
```bash
./setup_venv.sh myenv
source myenv/bin/activate
```

## Process Overview

This pipeline converts datasheets → Markdown → RAG database → KiCad symbols.

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `pdf_to_md_rag.py <datasheet.pdf> <output.md>` | Convert PDF datasheet to Markdown |
| 2 | `md_rag.py <output.md>` | Index Markdown for vector database queries |
| 3 | `query_vector_db_pinout.py "<extract pinout>"` | Retrieve structured pinout data |
| 4 | `pinout_wrapper.py "PART PACKAGE pinout"` | Generate KiCad symbol files |

### Example: OPA4182D (SOIC-14)

```bash
# Step 1: Convert datasheet PDF to Markdown
python pdf_to_md_rag.py tmp/opa4182.pdf tmp/opa4182.md

# Step 2: Index for RAG queries
python md_rag.py tmp/opa4182.md

# Step 3: Extract pinout from indexed data
python query_vector_db_pinout.py "OPA4182 SOIC-14 pinout"

# Step 4: Generate KiCad symbol
python pinout_wrapper.py "<OPA4182 SOIC-14 pinout>" \
  --part-number "OPA4182D" \
  --output "<OPA4182_soic14_pinout.md>"
```

### Example: Infineon PSoc4 (28-pin SSOP)

```bash
python pipeline_wrapper.py \
  --pdf "<tmp/infineon_psoc4.pdf>" \
  --md "<tmp/infineon_psoc4.md>" \
  --json "<tmp/infineon_psoc4.json>" \
  --package "28-pin SSOP" \
  --pin-count 28 \
  --template templates/symbol_template.kicad_sym \
  --out "output/psoc4.kicad_sym" \
  --validate \
  --verbose "no"
```

## Common Issues

| Issue | Solution |
|-------|----------|
| Ollama server not found | Start `ollama serve` in a separate terminal first |
| Model unavailable | Pull a model: `ollama pull llama3` or your preferred model |
| PDF conversion fails | Ensure PDF is text-friendly; complex scan images may need OCR preprocessing |
| Missing vector DB errors | Check that `md_rag.py` ran successfully before querying the database |

## Tips

- Keep example files in a `tmp/` directory during development
- Use `--verbose "no"` for production runs (reduces output)
- Test with small parts before running full pipelines on large datasheets