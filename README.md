# FORM-IC-01 — Arquitecturas Distribuidas en la Industria

**Estudiante:** Melanie Michelle Muñoz Vera · Aplicaciones Distribuidas.

**Caso:** DoorDash, plataforma Iguazu y arquitectura orientada a eventos (EDA). Registrado en el grupo de WhatsApp de la materia.

[Ver el informe en PDF](docs/informe.pdf)

## Archivos

- `docs/`: informe LaTeX, referencias y PDF.
- `evidencias/`: material de apoyo.

## Compilación

**Compilador:** pdfLaTeX. **Archivo principal:** `docs/informe.tex`.
**Bibliografía:** Biber, `biblatex` y estilo IEEE.

Desde la raíz del repositorio:

```text
cd docs
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
biber informe
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

**Dependencias:** TeX Live o MiKTeX con Biber y los paquetes `fontenc`, `babel` (español), `geometry`, `graphicx`, `csquotes`, `biblatex`, `biblatex-ieee` e `hyperref`. Conservar la estructura de carpetas al compilar.
