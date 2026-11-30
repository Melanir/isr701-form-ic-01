# FORM-IC-01 — Arquitecturas Distribuidas en la Industria

Investigación individual de Aplicaciones Distribuidas.

- **Estudiante:** Muñoz Vera Melanie Michelle.
- **Semana:** 5, del 23 al 29 de noviembre de 2026.
- **Cierre:** sábado 28 de noviembre de 2026, a las 23:59 (Ecuador).
- **Actividad vinculada:** preparación del informe TA-IND-02.

## Estado

Caso elegido: **DoorDash, plataforma Iguazu, arquitectura orientada a eventos (EDA)**. Melanie confirmó el registro en el foro del SGA. El análisis y las referencias están preparados; **falta la captura personal de lectura**, por lo que las evidencias todavía no están completas.

El análisis ocupa una página, sin contar carátula, referencias y anexo. Incluye descripción y escala, arquitectura anterior, motivos del cambio, beneficios, desafíos y propuestas para el PFC SGIRI. El ejemplo conocido es el diseño académico AeroAndes; no se afirma que esté implementado en producción.

## Organización

```text
docs/          Fuentes LaTeX, bibliografía y PDF del informe
evidencias/    Capturas originales de lectura de la fuente principal
```

Documento: [PDF del informe](docs/informe.pdf). Fuentes: `docs/informe.tex` incorpora `analisis.tex` y `evidencias.tex`; la bibliografía está en `docs/referencias.bib`. El anexo incluye el ejemplo conocido y la declaración breve de IA. La captura sigue pendiente, como se indica en este README.

## Compilación

**Compilador:** pdfLaTeX. **Bibliografía:** Biber con `biblatex` y estilo IEEE.

**Archivo principal:** `docs/informe.tex`.

Ejecutar desde la raíz del repositorio:

```text
cd docs
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
biber informe
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

Se necesita TeX Live o MiKTeX con pdfLaTeX y Biber. Se utilizan los paquetes `fontenc`, `babel` (español), `geometry`, `graphicx`, `csquotes`, `biblatex`, `biblatex-ieee` e `hyperref`. Debe conservarse la estructura de carpetas para cargar las capturas.

## Comprobaciones antes de entregar

- Registrar en el foro del SGA una empresa que no esté reservada por otro estudiante.
- Usar una fuente oficial verificable del caso y al menos dos referencias académicas de los últimos cinco años.
- Abrir cada DOI y contrastar autores, año, título, publicación, volumen y páginas o número de artículo con la obra real.
- Incluir una captura original de la fuente principal con los fragmentos subrayados o anotados por la estudiante.
- Incorporar un ejemplo de un sistema conocido de primera mano y justificar la relación con el estilo analizado.
- Comprobar que el análisis ocupa una página y que el PDF se regenera a partir de los archivos publicados.
- Documentar el uso de IA que corresponda al trabajo realizado.

## Estado de la evidencia y fecha

Para añadir la captura real, seguir `evidencias/README.md`. Cuando se reciba `evidencias/lectura-doordash.png`, habrá que incorporarla al LaTeX y recompilar. No se ha generado una captura para simular lectura personal.

El cierre comunicado fue el **28 de noviembre de 2026, 23:59**. Esta versión se completó el **30 de noviembre de 2026** y el historial conserva las fechas reales. Publicar después del cierre no acredita una entrega oportuna; su aceptación depende del docente.

Se utilizó Codex para búsqueda y contraste de fuentes, preparación de borradores, LaTeX, compilación y revisión del PDF, como declara el anexo. La estudiante debe revisar y comprender el contenido.

Ejemplo académico conocido: [diagrama AeroAndes del equipo MPZ](https://github.com/iMouraad/APPD_MPZ/blob/main/entrega-final/aeroandes-mpz.drawio).
