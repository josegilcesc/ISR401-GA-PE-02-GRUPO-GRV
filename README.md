# GA-PE-02 · Práctica experimental: elicitación y análisis de requisitos

Práctica experimental PE-U2 de Ingeniería de Requerimientos (ISR-401), paralelo B, UTEQ.
Caso del PFC: **PVIA**, plataforma de ventas con módulo de recomendación para establecimientos de suministros eléctricos de Quevedo.

Grupo GRV:

- Gilces Carranza José Ignacio
- Robinson Espinoza Jeanpierre
- Vélez Vinces Jostin Gustavo

## Archivos

```
./
├── README.md           este archivo
├── main.tex            archivo principal del informe
├── referencias.bib     referencias en estilo IEEE
├── main.pdf            PDF compilado
├── secciones/
│   ├── 01-marco-pvia.tex                  contexto y delimitación del sistema (Gilces)
│   ├── evidencias.tex                     planificación de la elicitación e instrumentos (Robinson)
│   ├── 04-actores-intenciones-istar.tex   actores e intenciones para i* 2.0 (Gilces)
│   └── istar-pvia-base.drawio             fuente editable del modelo i* en draw.io (Gilces)
└── figuras/            logos de la carátula
```

`main.tex` incluye las secciones del informe con `\InputIfFileExists`. Mientras una sección no está en el repositorio, el PDF muestra «Sección en elaboración» y la compilación no falla.

## Cómo compilar

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` + `bibtex` (TeX Live 2024 o posterior, o MiKTeX) |
| Archivo principal | `main.tex` |
| Bibliografía | `referencias.bib` con BibTeX, estilo `IEEEtran` |
| Paquetes | `inputenc`, `fontenc`, `lmodern`, `babel`, `geometry`, `graphicx`, `array`, `longtable`, `tabularx`, `booktabs`, `float`, `xcolor`, `colortbl`, `enumitem`, `fancyhdr`, `url`, `hyperref`; todos vienen en TeX Live completo, en MiKTeX y en Overleaf |

Desde la carpeta del repositorio clonado:

```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

Se compila dos veces al final para que se resuelvan las citas y las referencias cruzadas.

En Overleaf: subir todo el contenido del repositorio (con sus carpetas), elegir *Compiler* = **pdfLaTeX** y *Main document* = **main.tex**, y pulsar **Recompilar**.
