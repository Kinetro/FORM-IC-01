# FORM-IC-01

Investigación individual de Sistemas Distribuidos, Unidad 2.

**Tema:** Arquitectura orientada a eventos (EDA) en Spotify: migración de su infraestructura de entrega de eventos (EDI).

**Autor:** Luis David Quintero Rico.

## Compilación

Archivo principal: `main.tex`. Se necesita una distribución TeX Live o MiKTeX con pdfLaTeX, Biber y los paquetes babel (español), geometry, graphicx, csquotes, biblatex y biblatex-ieee.

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El PDF se genera como `main.pdf`.
