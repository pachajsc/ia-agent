# MIA-CV · Multi-agent CV tailoring

A small multi-agent pipeline that adapts a base CV to a specific job posting **without inventing experience**.
Three specialized agents run on **Claude Code** in headless mode, coordinated by a Python orchestrator that also renders the final CV as a styled PDF.

## How it works

```
datos/mi_cv_base.docx ──► Extractor ──────────► outputs/perfil_extraido.json ──┐
                                                                               ├──► Adaptador ──► outputs/CV_FINAL_ADAPTADO.md ──► PDF
datos/oferta_empleo.txt ─► AnalistaPuesto ────► outputs/analisis_vacante.json ─┘
```

1. **Extractor** reads the base CV and turns it into a structured JSON profile.
2. **AnalistaPuesto** analyzes the job posting and extracts requirements, keywords and priorities.
3. Both run **in parallel** (`ThreadPoolExecutor`).
4. **Adaptador** combines both outputs and writes a tailored CV in Markdown.
5. The orchestrator converts the Markdown into a clean, ATS-friendly PDF with ReportLab (IBM Plex Sans).

## Guardrails

- Each agent only uses information present in its input files. Missing data is reported, never made up.
- No invented or exaggerated experience, figures, dates, titles or skills.
- Agents run with restricted tools (`Read` and `Edit(outputs/**)`), so they can only write their own output.
- The orchestrator fails fast if an agent errors or doesn't produce its expected file.
- The active role is selected through the `AGENTE_ACTUAL` environment variable; instructions per role live in `.claude/agents/`.

## Project structure

```
.claude/agents/   # Instructions for each agent (extractor, analista_puesto, adaptador)
CLAUDE.md         # Shared rules and role routing
orquestador.py    # Orchestrator: runs the agents and renders the PDF
datos/            # Inputs: base CV (.docx) and job posting (.txt)
outputs/          # Generated JSON, Markdown and PDF
fuentes/          # IBM Plex Sans fonts (OFL)
```

## Usage

Requirements: Python 3.10+, [Claude Code](https://docs.claude.com/en/docs/claude-code) CLI authenticated, and:

```bash
pip install python-docx reportlab
```

1. Put your CV in `datos/mi_cv_base.docx`.
2. Paste the job posting into `datos/oferta_empleo.txt`.
3. Run:

```bash
python orquestador.py
```

The tailored CV is written to `outputs/CV_FINAL_ADAPTADO.md` and `outputs/CV_FINAL_ADAPTADO.pdf`.

## Tech

Python · Claude Code (headless, `claude -p`) · Multi-agent orchestration · python-docx · ReportLab
