# Spec: Sitio académico personal de Julián A. Quimbayo (V1)

Estado: aprobada el 2026-12-21, con las respuestas del usuario incorporadas (ver "Decisiones").
Fecha: 2026-12-21.
Proyecto independiente. No tiene relación con CasberAI ni con ningún otro repositorio local.

## Objetivo

Publicar un sitio académico personal en `https://jaquimbayoc7.github.io`, construido con Jekyll y la plantilla [al-folio](https://github.com/alshedivat/al-folio). El estilo de referencia es [katewenqizhu.github.io](https://katewenqizhu.github.io/), que usa la misma plantilla. El contenido sale del CV actualizado (diciembre de 2026) y del perfil de GitHub `jaquimbayoc7`.

El sitio reemplaza el repositorio `jaquimbayoc7.github.io` que existe hoy (HTML, sin cambios desde octubre de 2022). Por decisión del usuario, ese repositorio se elimina y se crea uno nuevo desde la plantilla.

Público del sitio:

- Comités de selección y coordinaciones académicas de posgrado (convocatorias docentes, doctorado).
- Coautores, revisores y comités de eventos (IEEE, Frontiers, ICAI).
- Estudiantes de sus cursos, que buscan material y repositorios.

Al terminar, quien visite el sitio debe poder, en menos de un minuto: saber quién es, en qué investiga y dónde enseña; ver sus publicaciones con DOI; descargar el CV en PDF; y llegar a su GitHub, LinkedIn y Google Scholar.

## Supuestos

1. Idioma principal: español (Colombia), con `lang: es`. El sitio también se podrá leer en inglés (decisión 11), como tarea final. Los textos fijos del tema que no se traduzcan solos se tratan en T13.
2. Se crea el repositorio nuevo con "Use this template" de al-folio (no fork), público, rama `main`, despliegue por GitHub Actions a la rama `gh-pages`.
3. La versión de al-folio es la última estable (v1.2 a la fecha), con los gems fijados en el `Gemfile` tal como vienen.
4. Vista local: Docker (`docker compose up`) sobre WSL2, que es lo que recomienda al-folio para Windows. Si Docker no está instalado, se valida con el build de GitHub Actions y se revisa el sitio publicado.
5. Foto de perfil: la foto profesional que entregó el usuario (`spec/insumos/prof_pic.jpg`, 400 × 400 px).
6. No se publican el teléfono ni la dirección. El correo se muestra protegido contra bots (plugin `al_email_protect` o equivalente).
7. Las fechas del CV se publican con las correcciones de la sección "Decisiones".

## Stack

- Jekyll 4.x con el tema `al_folio_core` (gems fijados en el `Gemfile` de la plantilla).
- Ruby 3.3.5 en CI (lo define el workflow `deploy.yml` de la plantilla).
- Bibliografía con `jekyll-scholar` a partir de `_bibliography/papers.bib`.
- CV con RenderCV (`_data/cv.yml`), que genera también el PDF con el workflow `render-cv.yml`.
- GitHub Pages servido desde la rama `gh-pages`.

## Comandos

```bash
# Vista local (WSL2 + Docker), en http://localhost:8080
docker compose pull
docker compose up

# Alternativa sin Docker (no soportada oficialmente por al-folio), en http://localhost:4000
bundle install
bundle exec jekyll serve

# Build de producción (el que corre en CI)
JEKYLL_ENV=production bundle exec jekyll build

# Formato (mismo check que corre la plantilla en CI)
npx prettier . --check

# Despliegue: automático con cada push a main (workflow "Deploy site").
# Manual: GitHub > Actions > Deploy site > Run workflow.
```

## Estructura del proyecto

Solo se tocan los archivos de contenido y configuración. Todo lo demás queda como viene en la plantilla.

```
_config.yml              → nombre, url, baseurl vacío, lang: es, scholar, plugins
_pages/about.md          → inicio: bio, intereses, noticias, publicaciones seleccionadas
_pages/publications.md   → publicaciones agrupadas por año
_pages/projects.md       → proyectos de investigación y registros de software
_pages/teaching.md       → docencia actual y anterior
_pages/cv.md             → CV (RenderCV) con botón de descarga en PDF
_pages/repositories.md   → repositorios destacados de GitHub
_bibliography/papers.bib → las 17 publicaciones del CV en BibTeX
_data/cv.yml             → CV estructurado
_data/socials.yml        → GitHub, LinkedIn, Google Scholar, ORCID, correo
_data/repositories.yml   → repositorios de GitHub que se muestran
_news/                   → noticias de la página de inicio
_projects/               → una ficha por proyecto destacado
assets/img/prof_pic.jpg  → foto de perfil
spec/, tasks/            → esta spec y el plan (no se publican: van en exclude)
spec/insumos/            → CV en PDF original y foto. Va en .gitignore: el PDF original
                           tiene el teléfono y no debe subirse al repositorio público
```

Las páginas y colecciones de ejemplo que no se usen (blog, books, dropdown de ejemplo, etc.) se ocultan con `nav: false` o se excluyen en `_config.yml`.

## Contenido por sección

| Sección (menú)    | Fuente                                       | Contenido                                                                                                                                                                    |
| ----------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sobre mí (inicio) | Perfil del CV                                | Bio en tercera persona o primera persona (a definir), cargo actual, intereses de investigación, 5 a 8 noticias recientes, 4 a 6 publicaciones seleccionadas, iconos de redes |
| Publicaciones     | Sección Publicaciones del CV                 | 17 entradas: PLoS ONE (2), IEEE AmITIC (7), Springer ICAI (3), revistas (2), EDULEARN (1), 2025 sin datos completos (2). Con DOI y enlace cuando existan                     |
| Proyectos         | Proyectos, Registros de software, Innovación | 14 proyectos de investigación, 4 registros de software, 8 innovaciones. En tarjetas, con 6 a 8 destacados con ficha propia                                                   |
| Docencia          | Experiencia laboral                          | U. Central (Maestría), CUN (Especializaciones), CORHUILA (pregrado y especializaciones), creación de programas ante el MEN                                                   |
| Repositorios      | GitHub                                       | 6 a 10 repositorios elegidos por el usuario y estadísticas de GitHub                                                                                                         |
| CV                | CV completo                                  | Experiencia, educación, premios, certificaciones, idiomas, servicio como evaluador, botón de PDF                                                                             |

Premios y Servicio (evaluador en Frontiers e IEEE) van dentro del CV y de la página de inicio, no como páginas aparte.

## Estilo de código y contenido

- Se siguen las convenciones de al-folio y su configuración de Prettier; no se cambian layouts ni estilos del tema en V1.
- Las entradas BibTeX usan claves `apellidoAÑOpalabra` y los campos que al-folio convierte en botones:

```bibtex
@article{zambrano2021machine,
  title     = {Machine learning for manually-measured water quality prediction in fish farming},
  author    = {Zambrano, Andr{\'e}s F. and Giraldo, Luis F. and Quimbayo, Juli{\'a}n and Medina, Brayan and Castillo, E.},
  journal   = {PLoS ONE},
  volume    = {16},
  number    = {8},
  pages     = {e0256380},
  year      = {2021},
  doi       = {10.1371/journal.pone.0256380},
  abbr      = {PLoS ONE},
  selected  = {true}
}
```

- El nombre del autor se resalta con `scholar.last_name: [Quimbayo, Quimbayo-Castro, Castro]` y `scholar.first_name: [Julián, Julian, J.]`, porque el CV lo cita de varias formas.
- Textos en español de Colombia, con tildes. Fechas como "agosto de 2026".

## Pruebas y verificación

No hay código propio que probar con pruebas unitarias. La verificación es:

1. El workflow "Deploy site" termina en verde y crea o actualiza `gh-pages`.
2. El workflow de Prettier y el de enlaces rotos (lychee) de la plantilla pasan.
3. Revisión manual del sitio publicado en escritorio y móvil, con tema claro y oscuro.
4. Lighthouse en la página de inicio: Rendimiento ≥ 85, Accesibilidad ≥ 90, Buenas prácticas ≥ 90, SEO ≥ 90.
5. Cotejo de cada publicación contra el CV (autores, año, DOI) y de cada DOI contra doi.org.

## Límites

- Siempre:
  - Revisar el sitio en local o en el build de CI antes de dar una tarea por terminada.
  - Cotejar todo dato publicado contra el CV. Si un dato no está en el CV, no se inventa.
  - Mantener `baseurl:` presente y vacío en `_config.yml`.
- Preguntar antes:
  - Eliminar el repositorio `jaquimbayoc7.github.io` actual (ya autorizado en principio; se confirma justo antes de ejecutar, después de hacer una copia local).
  - Cada `git push` y cada cambio en la configuración de GitHub (Pages, permisos de Actions, secretos).
  - Agregar plugins, cambiar versiones de gems o modificar layouts del tema.
  - Publicar cualquier dato de contacto adicional al correo.
- Nunca:
  - Publicar el teléfono, la dirección ni documentos de identidad.
  - Subir al repositorio `spec/insumos/` (el CV original en PDF incluye el teléfono).
  - Copiar textos, imágenes o contenido del sitio de referencia: solo se toma como guía de estructura.
  - Hacer commit de tokens o secretos (PAT, tokens de Lighthouse, etc.).
  - Tocar la rama `gh-pages` a mano.
  - Mezclar este proyecto con CasberAI.

## Criterios de éxito

1. `https://jaquimbayoc7.github.io` responde con el nuevo sitio y el repositorio anterior ya no existe.
2. El menú muestra: Sobre mí, Publicaciones, Proyectos, En curso, Experiencia, Docencia, Repositorios, CV (decisión 12). No queda ningún contenido de ejemplo de al-folio (nombre, publicaciones, noticias o proyectos de demo).
3. Las 17 publicaciones del CV aparecen, agrupadas por año, con su DOI o enlace cuando lo tienen, y con el nombre de Julián resaltado.
4. La página de CV muestra experiencia, educación, premios, certificaciones y servicio, y el botón de PDF descarga un archivo válido.
5. La página de inicio tiene foto, bio, noticias y publicaciones seleccionadas, e iconos a Google Scholar, ORCID, ResearchGate, CvLAC, LinkedIn, GitHub y correo.
6. El teléfono no aparece en ninguna página ni en el PDF del CV.
7. El sitio se ve bien en móvil (ancho 375 px) y en tema oscuro.
8. Los checks de la sección "Pruebas y verificación" pasan.
9. El sitio se puede leer en inglés: hay un selector de idioma en el menú, todas las secciones del menú tienen versión en inglés y el CV en PDF existe también en inglés (decisión 11).

## Fuera de alcance (V2)

- (La versión en inglés pasó a V1 por decisión 11; se hace al final, en T13 y T14.)
- Punto de control con el estado y los pendientes: [tasks/v2.md](../tasks/v2.md).
- Blog o artículos: requiere contenido que aún no existe.
- Dominio propio (por ejemplo `julianquimbayo.co`): implica compra y DNS.
- Citas automáticas de Google Scholar (`update-citations.yml`): necesita el perfil de Scholar y un token.
- Badge automático de Lighthouse: necesita un token adicional.
- Analítica de visitas y comentarios (giscus): requieren cuentas externas y aviso de cookies.
- Personalización visual del tema (colores, tipografía propia): V1 usa el tema tal como viene.
- Páginas aparte de Charlas o Premios: en V1 van dentro del CV.

## Decisiones (respuestas del usuario, 2026-12-21)

1. **Fechas del CV.**
   - CORHUILA, Docente e Investigador: **2020 a 2026** (no agosto de 2022). Así cuadran los premios de 2020 y 2021.
   - Coordinador de Especializaciones (abril a agosto de 2024): correcto, simultáneo con la docencia.
   - El resto de fechas se publica como está en el CV.
2. **Enlaces académicos** (van en `_data/socials.yml` y en el CV):
   - Google Scholar: `https://scholar.google.com/citations?user=h9e36C4AAAAJ&hl=es` (id `h9e36C4AAAAJ`)
   - ORCID: `https://orcid.org/0000-0001-6846-9997`
   - ResearchGate: `https://www.researchgate.net/profile/Julian-Quimbayo-Castro`
   - CvLAC: `https://scienti.minciencias.gov.co/cvlac/visualizador/generarCurriculoCv.do?cod_rh=0001538130`
   - LinkedIn: `https://www.linkedin.com/in/julian-quimbayo-castro-11707463/`
   - GitHub: `https://github.com/jaquimbayoc7`
3. **Foto:** la foto profesional entregada (`spec/insumos/prof_pic.jpg`).
4. **Repositorios a mostrar:** sin respuesta; se usa la lista propuesta (`health-access-bridge`, `andamiaje-python`, `fine-tuning-nlp-transformers`, `Api-Prediccion-Regresion-Cuantiles-SLA-Tickets`, `mamba-student-profiles`, `HybridModelDisability`, `etlweatherstack`, `fundamentos-datos-python`). Se puede ajustar en la revisión.
5. **Voz de la bio:** sin respuesta; se usa primera persona, como el sitio de referencia. Se puede ajustar en la revisión.
6. **Herramientas locales:** sin confirmar. La primera tarea del plan verifica si hay Docker; si no, se valida con el build de GitHub Actions.
7. **Repositorio actual:** se elimina y se crea el nuevo. Antes se guarda una copia local (`git clone --mirror`) fuera del proyecto.

## Decisiones (segunda ronda, 2026-12-21)

8. **Publicaciones.** Se completan autores, DOI, páginas y venue con los registros de Crossref (IEEE Xplore, Springer, EDULEARN, CIE). Las dos de 2025 que no tenían venue son de AmITIC 2025 (IEEE). "Effect of Early Intervention… CS1" se publica con año **2025**, como en el CV, aunque Crossref la fecha en octubre de 2024.
9. **Cargos actuales.** CUN: "Docente de tiempo completo, Especialización en Analítica de Datos y Especialización en Inteligencia de Negocio", desde agosto de 2026. Universidad Central: "Docente de Machine Learning, Maestría en Analítica de Datos". La certificación de idioma es **TOEFL ITP** (el CV dice IPT por error).
10. **Textos fijos en inglés e idioma del sitio.** Los textos que la plantilla no traduce (por ejemplo "Experience", "Education", "Contact Information", "Present" en la página del CV) se dejan como están en V1. Al final, cuando el producto esté listo, se hace la tarea T13: traducirlos y dejar preparado el sitio para cambiar a inglés con un plugin de idiomas (por ejemplo `jekyll-polyglot` o el que recomiende al-folio v1). Ver decisión 11: la versión en inglés completa también entra.
11. **Sitio también en inglés** (pedido del usuario, 2026-12-21). El sitio se podrá leer en español y en inglés. Se hace al final, con la versión en español publicada y aprobada:
    - **T13, base bilingüe:** al-folio v1 no trae soporte de idiomas (en `al-org-dev` solo existe `al-rtl`). Se evalúa `jekyll-polyglot` en una rama aparte (compatibilidad con jekyll-scholar, al_folio_cv, al_search y el tiempo de build). Si no funciona bien, la alternativa sin plugin es publicar las páginas en inglés bajo `/en/` con un enlace "English / Español" en el menú. Agregar el plugin cambia `Gemfile` y `_config.yml`, así que se confirma con el usuario antes de hacerlo.
    - **T14, contenido en inglés:** traducir la bio, las noticias, las fichas de proyectos, En curso, Experiencia, Docencia, Repositorios y el CV (página y PDF en inglés con un segundo archivo de RenderCV). La traducción sale del texto en español ya aprobado: no se agrega ningún dato nuevo. Los títulos de las publicaciones quedan en su idioma original.
    - El español sigue siendo el idioma principal (raíz `/`).
12. **Dos secciones nuevas en el menú** (pedido del usuario, 2026-12-21). El menú pasa a 8 secciones: Sobre mí, Publicaciones, Proyectos, **En curso**, **Experiencia**, Docencia, Repositorios, CV.
    - **En curso** (`/en-curso/`): CasBer AI, Califica AI, Conteo Niñez y AI Virtual Influencers, con la descripción que dio el usuario, más el proyecto del LLM para tutoría adaptativa (en curso según el CV). Sin fechas ni enlaces mientras el usuario no los dé. Mencionar CasBer AI como proyecto es contenido pedido por el usuario; la regla de no mezclar este proyecto con CasberAI se refiere al código y los repositorios, que siguen separados.
    - **Experiencia** (`/experiencia/`): experiencia profesional en la industria con el texto que entregó el usuario (Q-Vision, UTEL, VidralCORD y CORHUILA como científico de datos). Ese texto reemplaza al del CV en PDF para esos cargos: agrega VidralCORD (febrero de 2018 – febrero de 2020) y el reconocimiento "Mejor Profesional BI 2023" (Q-Vision), y cambia cargos y cifras de Q-Vision y UTEL. `_data/cv.yml` se actualizó igual, para que la página y el CV digan lo mismo.

## Decisiones (tercera ronda, 2027-01-01)

13. **Publicaciones de 2026.** Se agregan las tres ponencias de AmITIC 2026 (IEEE) con los datos de Crossref por DOI (`10.1109/AMITIC71172.2026.11852485`, `…11852499`, `…11852565`).
14. **CV de enero de 2027** (versión entregada para UCompensar). Se fusiona con el CV del sitio; no lo reemplaza:
    - Se conservan las decisiones 9 y 12: cargos de la Universidad Central y la CUN, TOEFL **ITP** (el PDF sigue diciendo IPT), textos de industria, VidralCORD y "Mejor Profesional BI 2023".
    - Se mantiene el titular de docencia e IA; el PDF nuevo pone por delante la gestión académica, pero el usuario eligió el actual.
    - Se agregan: el cargo de docente catedrático en CORHUILA (2017–2020); el resumen y dos viñetas nuevas de "Docente e Investigador" (diseño curricular e investigación); la maestría de Univalle como materias terminadas en agosto de 2025, pendiente fecha de grado (esto corrige la noticia de agosto de 2025 y la bio, que decían que la estaba empezando o cursando); dos habilidades (gestión académica, sistemas de información); las certificaciones de Claude Academy con su enlace de verificación; y las secciones Proyectos de investigación (14), Registros de software (4) e Innovación en procesos empresariales (8).
    - Se quitan las certificaciones de Alation (vencidas en diciembre de 2026) y la de Databricks (vence en enero de 2027).
    - Las publicaciones del CV salen de `_bibliography/papers.bib` (datos de Crossref, decisión 8), en dos secciones por años: RenderCV no parte una sección de texto entre páginas, y una sola sección de 20 publicaciones se cortaba en el PDF.
    - No se agregó la sección "Permanencia y relacionamiento con colegios y empresas".
15. **Override del CV.** `_includes/cv/render.liquid` aplica `markdownify` al campo `details` de las entradas label/details, para que los enlaces funcionen en la página web. Registrado en `.al-folio-overrides.yml`.
