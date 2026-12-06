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
│   ├── evidencias.tex                     planificación, ejecución y tabulación de la elicitación (Robinson)
│   ├── requisitos.tex                     30 requisitos crudos con tipo y fuente (Robinson)
│   ├── priorizacion.tex                   propuesta de priorización MoSCoW (Robinson)
│   ├── conflictos.tex                     conflictos entre requisitos y su resolución
│   ├── 06-conclusiones-consistencia.tex   conclusiones del proceso de elicitación y análisis (Gilces)
│   ├── 04-actores-intenciones-istar.tex   actores e intenciones para i* 2.0 (Gilces)
│   ├── 04-modelos-sd-sr-istar.tex         modelos SD y SR en i* 2.0 (Gilces)
│   ├── istar-pvia-base.drawio             fuente editable del modelo i* base en draw.io (Gilces)
│   ├── casos_uso.tex                      diagrama de casos de uso y especificación de CU-02, CU-06 y CU-08 (Vélez)
│   └── historias_bdd.tex                  cinco historias de usuario en BDD, evaluación INVEST y caso de mal uso MU-01 (Vélez)
├── anexos/
│   └── ACTA-ELI-SH-05_transcripcion.pdf   transcripción anonimizada de la entrevista al digitador (Robinson)
├── modelos/
│   ├── casos-de-uso-pvia-pe02.mdj         fuente editable del diagrama de casos de uso en StarUML (Vélez)
│   └── istar-sd-sr-pvia.drawio            fuente editable de los modelos SD y SR en draw.io (Gilces)
└── figuras/
    ├── istar-sd-sr-pvia-SD-PVIA.png       modelo SD en i* 2.0 exportado desde draw.io
    ├── casos-de-uso-pvia-pe02.png         diagrama de casos de uso exportado desde StarUML
    ├── logo-uteq.png
    └── logo-fcc.png
```

`main.tex` incluye las secciones del informe con `\InputIfFileExists`. Mientras una sección no está en el repositorio, el PDF muestra «Sección en elaboración» y la compilación no falla.

Los consentimientos firmados no se publican en este repositorio, conforme a la Ley Orgánica de Protección de Datos Personales; el informe registra la huella SHA-256 del consentimiento retirado.

El modelo `modelos/casos-de-uso-pvia-pe02.mdj` se abre con StarUML. Parte del diagrama del taller FORM-TL-03 y agrega CU-08 y el actor general «Vendedor de mostrador».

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
