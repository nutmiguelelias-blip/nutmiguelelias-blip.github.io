# Miguel Elías Flores — Portal Académico Estático

Portal estático en GitHub Pages (`https://nutmiguelelias-blip.github.io/`) que sirve fichas bibliográficas individuales y copias PDF byte a byte verificadas (MD5) de los **22 preprints** publicados en Zenodo, enlazados a **OpenAIRE Graph**, **OpenAlex** y **ORCID** (`0009-0006-6405-8422`).

## Estructura

- `index.html`: catálogo estático completo de los 22 preprints.
- `papers/<slug>/index.html`: ficha individual con metaetiquetas `Highwire Press` (`citation_*`), `Dublin Core` y `JSON-LD (ScholarlyArticle)`, y su PDF canónico en el mismo subdirectorio.
- `publications.bib`: archivo BibTeX con las 22 entradas.
- `sitemap.xml` y `robots.txt`: archivos de descubrimiento para rastreadores académicos.
- `scholar-import/index.html`: consola auxiliar (`noindex, nofollow`) para carga rápida en perfil de Google Académico y puente hacia OSF Preprints / HAL.

## Licencias y archivo maestro

Este portal **no** altera ni relicencia los trabajos: cada preprint conserva la licencia exacta declarada en su registro maestro de Zenodo (`CC BY 4.0`, `other-open` u `other-nc`). Los paquetes completos (datos, código, demostraciones Lean 4 y sumas de verificación) residen de forma inmutable en Zenodo.
