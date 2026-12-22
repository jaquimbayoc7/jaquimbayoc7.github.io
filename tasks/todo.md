# Tareas: Sitio académico personal (V1)

Spec: [spec/SPEC.md](../spec/SPEC.md) · Plan: [plan.md](plan.md)

Reglas para todas las tareas:

- Antes de cada commit, revisar `git status`: `spec/insumos/` no debe aparecer.
- Cada `git push` y cada cambio en la configuración de GitHub se confirma con el usuario.
- Todo dato publicado se coteja contra el CV (`spec/insumos/CV_Julian_Quimbayo.pdf`) y las decisiones de la spec.

---

## Fase 1: Base

### T1: Verificar herramientas y respaldar el repositorio actual

**Descripción:** Comprobar git, `gh` (sesión iniciada y permiso `delete_repo`) y Docker/WSL2. Guardar una copia completa del `jaquimbayoc7.github.io` actual fuera del proyecto.

**Criterios de aceptación:**

- [x] Queda anotado qué herramientas hay: git, `gh` con sesión, Docker con WSL2 (sí o no)
- [x] Existe `C:\Users\jaqui\OneDrive\Documentos\GitHub\_respaldos\jaquimbayoc7.github.io-2022.git` (con `git clone --mirror`)
- [x] `gh auth status` muestra el permiso `delete_repo` (agregado por el usuario el 2026-12-21)

**Verificación:**

- [x] `git -C <respaldo> log --oneline | head` muestra el historial del repositorio viejo

**Registro (2026-12-21):**

- git 2.56.0; `gh` 2.101.0 con sesión de `jaquimbayoc7`, permisos `gist`, `read:org`, `repo`, `workflow`. **Falta `delete_repo`.**
- Docker 29.10.2 instalado, con WSL2 (distribución `docker-desktop`), pero Docker Desktop no estaba abierto: hay que iniciarlo para la vista local.
- Ruby no está instalado. Node v24.22.1 (sirve para `npx prettier`).
- Respaldo: `git clone --mirror` con 20 commits, rama `main`, último `d5beefe Add files via upload`; `git fsck` sin errores.
- Para cerrar T1, el usuario ejecuta en su terminal: `gh auth refresh -h github.com -s delete_repo` (abre el navegador).

**Dependencias:** ninguna · **Archivos:** ninguno del proyecto · **Tamaño:** XS

### T2: Eliminar el repositorio viejo, crear el nuevo y conectar la carpeta local

**Descripción:** Con la confirmación del usuario: borrar `jaquimbayoc7/jaquimbayoc7.github.io`, crear el nuevo desde la plantilla (`gh repo create jaquimbayoc7.github.io --template alshedivat/al-folio --public`) y traer `main` a esta carpeta sin tocar `spec/`, `tasks/` ni `CLAUDE.md`.

**Criterios de aceptación:**

- [x] El repositorio nuevo existe en GitHub, creado desde al-folio, y el viejo ya no
- [x] La carpeta local tiene `origin` apuntando al repositorio nuevo y la rama `main` con los archivos de la plantilla
- [x] `.gitignore` incluye `spec/insumos/`

**Verificación:**

- [x] `gh repo view jaquimbayoc7/jaquimbayoc7.github.io --json templateRepository` muestra al-folio
- [x] `git status` no lista `spec/insumos/`

**Registro (2026-12-21):** repositorio viejo eliminado tras el respaldo; nuevo creado con `--template alshedivat/al-folio` (al-folio v1, basado en gems). La plantilla trae su propio `CLAUDE.md`: se conservó el del proyecto y se le agregó `@AGENTS.md` (guía técnica de la plantilla).

**Dependencias:** T1 · **Archivos:** `.gitignore` · **Tamaño:** S

### T3: Configuración base y primer despliegue

**Descripción:** Ajustar `_config.yml` y desplegar todavía con la demo, para probar el flujo completo de publicación.

**Criterios de aceptación:**

- [x] `_config.yml`: `first_name: Julián`, `middle_name: A.`, `last_name: Quimbayo`, `description`, `footer_text`, `keywords`, `lang: es`, `url: https://jaquimbayoc7.github.io`, `baseurl:` vacío, `scholar.first_name`/`last_name` con todas las variantes del nombre, y `spec`, `tasks`, `CLAUDE.md` en `exclude`
- [x] En GitHub: Actions habilitadas, permisos "Read and write", y Pages desde la rama `gh-pages`
- [x] El sitio responde en `https://jaquimbayoc7.github.io` con el nombre nuevo en el encabezado

**Verificación:**

- [x] `gh run list --workflow "Deploy site" --limit 1` termina en `success`
- [x] Manual: abrir el sitio y ver el nombre; las rutas `/spec/` y `/tasks/` dan 404

**Dependencias:** T2 · **Archivos:** `_config.yml` · **Tamaño:** XS

**Registro (2026-12-21):** el primer despliegue falló con `Unavailable version 3.3.5 for ruby on ubuntu-26.04`: `ubuntu-latest` pasó a 26.04. Se fijó `runs-on: ubuntu-24.04` en los 8 workflows que usan Ruby (commit `b571bd0`); Ruby y gems sin cambios. Pages estaba en `main` (build legacy, fallaba); el usuario lo pasó a `gh-pages` y pidió un build nuevo. Sitio en 200; `/spec/SPEC.md`, `/tasks/todo.md` y `/CLAUDE.md` dan 404.

### Punto de control 1

- [x] Sitio publicado con la demo y el workflow en verde
- [x] Revisión con el usuario antes de seguir

---

## Fase 2: Contenido

### T4: Página de inicio

**Descripción:** Bio en primera persona a partir del perfil del CV, foto profesional, cargo actual (U. Central y CUN), intereses de investigación y redes.

**Criterios de aceptación:**

- [x] `_pages/about.md` con subtítulo (cargo e instituciones), bio de 2 o 3 párrafos e intereses, sin datos que no estén en el CV
- [x] `assets/img/prof_pic.jpg` es la foto entregada
- [x] `_data/socials.yml` con Scholar, ORCID, ResearchGate, CvLAC, LinkedIn, GitHub y correo (protegido); sin teléfono

**Verificación:**

- [x] Build de CI en verde
- [x] Íconos y correo: Scholar, CvLAC y GitHub responden 200; ORCID (403), ResearchGate (403) y LinkedIn (999) bloquean consultas automáticas y sus URL coinciden con la spec: falta que el usuario los abra con un clic. El correo no aparece en texto plano (enlace protegido).

**Dependencias:** T3 · **Archivos:** `_pages/about.md`, `_data/socials.yml`, `assets/img/prof_pic.jpg` · **Tamaño:** S

**Registro (2026-12-21):** en el sitio publicado el correo salía en texto plano: como `mailto:` en el ícono de redes y codificado con `%xx` en el buscador (ctrl+k) de todas las páginas. `al_folio_core` 1.0.15 no pasa los íconos de `jekyll-socials` por `al_email_protect`. Solución sin tocar el tema: `email` sale de `_data/socials.yml` y el correo va en el cuerpo de `about.md` con `{% al_email_protect_link %}` (partido en el HTML, se copia al hacer clic). Quedan 6 íconos (Scholar, ORCID, ResearchGate, CvLAC, LinkedIn, GitHub) más el enlace de correo protegido. Falta verificar en el sitio después del push de este cambio.

### T5: Noticias

**Descripción:** Reemplazar las noticias de demostración por 5 a 8 reales del CV (docencia en U. Central y CUN en 2026, inicio del doctorado, publicaciones en ICAI 2025, maestría en Univalle, premios).

**Criterios de aceptación:**

- [x] `_news/` solo contiene noticias reales, con fechas del CV
- [x] La página de inicio muestra las más recientes

**Verificación:**

- [x] Manual: ninguna noticia de demostración en el inicio

**Dependencias:** T4 · **Archivos:** `_news/*.md` · **Tamaño:** S

### T6: Publicaciones

**Descripción:** Pasar las 17 publicaciones del CV a BibTeX y marcar 4 a 6 como seleccionadas para el inicio.

**Criterios de aceptación:**

- [x] `_bibliography/papers.bib` tiene las 17 entradas y ninguna de la demo, con `doi` cuando el CV lo da y `abbr` (PLoS ONE, IEEE, Springer, EDULEARN, etc.)
- [x] El nombre de Julián aparece resaltado en todas las entradas
- [x] `_pages/publications.md` en español; el inicio muestra las seleccionadas

**Verificación:**

- [x] Build de CI en verde (sin errores de BibTeX)
- [x] Manual: 17 entradas agrupadas por año; cada DOI abre la publicación correcta en doi.org

**Dependencias:** T3 · **Archivos:** `_bibliography/papers.bib`, `_pages/publications.md` · **Tamaño:** M

**Registro (2026-12-21):** 17 entradas, todas con DOI (completadas con Crossref por decisión 8 de la spec), agrupadas por año de 2021 a 2025, 6 seleccionadas en el inicio. El nombre sale resaltado en las 17; en las entradas con muchos autores queda dentro de "N more authors" hasta expandir, que es el comportamiento de la plantilla.

### T7: CV con PDF

**Descripción:** CV completo en RenderCV con experiencia (CORHUILA docencia 2020–2026), educación, premios, certificaciones, idiomas, servicio como evaluador y creación de programas. PDF generado por el workflow.

**Criterios de aceptación:**

- [x] `_data/cv.yml` con todas las secciones; `_pages/cv.md` con `cv_format: rendercv` y `cv_pdf`; `assets/json/resume.json` eliminado
- [x] El workflow `render-cv.yml` genera el PDF y el botón lo descarga
- [x] Ni la página ni el PDF contienen el teléfono

**Verificación:**

- [x] `gh run list --workflow render-cv.yml --limit 1` en `success`
- [x] Manual: descargar el PDF y buscar "315" y "+57": sin resultados

**Dependencias:** T3 · **Archivos:** `_data/cv.yml`, `_pages/cv.md`, `assets/json/resume.json` · **Tamaño:** M

**Registro (2026-12-21):** `Render a CV` en verde; PDF de 3 páginas en `assets/rendercv/rendercv_output/Julian_Quimbayo_CV.pdf`, sin "315", "+57" ni correo. La página CV no lleva correo porque la gem `al_folio_cv` lo mostraría en texto plano. Títulos "Experience"/"Education" en inglés: van a T13.

### Punto de control 2

- [x] Inicio, noticias, publicaciones y CV con contenido real
- [x] Revisión del usuario (bio, voz, publicaciones seleccionadas) (aprobado el 2026-12-21)

### T8: Proyectos

**Descripción:** Página de proyectos en tarjetas: 6 a 8 fichas destacadas (por ejemplo LLM para tutoría en Python, Tiny ML piscícola, modelo de ensamble de discapacidad, predicción de deserción, BiteApp, Health Access Bridge) y una lista del resto de proyectos, registros de software e innovaciones.

**Criterios de aceptación:**

- [x] `_projects/` solo tiene fichas reales con título, descripción, fechas y tipo del CV
- [x] `_pages/projects.md` en español, con categorías (investigación, software registrado, innovación)
- [x] Ninguna imagen de demostración

**Verificación:**

- [x] Cada tarjeta abre su ficha (8, en español e inglés) y los 3 enlaces a GitHub (andamiaje-python, health-access-bridge, HybridModelDisability) responden 200

**Dependencias:** T3 · **Archivos:** `_projects/*.md`, `_pages/projects.md` · **Tamaño:** M

### T9: Docencia

**Descripción:** Página de docencia: U. Central (Machine Learning, Proyecto de Intervención 2), CUN (5 cursos), CORHUILA (pregrado y especializaciones, 2020–2026), coordinación de especializaciones y creación de programas ante el MEN.

**Criterios de aceptación:**

- [x] `_pages/teaching.md` con las secciones por institución y fechas del CV corregidas
- [x] Aparece en el menú como "Docencia"

**Verificación:**

- [x] Manual: fechas cotejadas con la sección "Decisiones" de la spec

**Dependencias:** T3 · **Archivos:** `_pages/teaching.md` · **Tamaño:** S

### T10: Repositorios

**Descripción:** Página de repositorios con las estadísticas de GitHub de `jaquimbayoc7` y los 8 repositorios elegidos en la spec.

**Criterios de aceptación:**

- [x] `_data/repositories.yml` con el usuario `jaquimbayoc7` y los 8 repositorios
- [x] La página aparece en el menú como "Repositorios"

**Verificación:**

- [x] Manual: las tarjetas cargan y cada una enlaza a su repositorio

**Dependencias:** T3 · **Archivos:** `_data/repositories.yml`, `_pages/repositories.md` · **Tamaño:** XS

### Punto de control 3

- [x] Todas las secciones con contenido real
- [x] Revisión del usuario de proyectos, docencia y repositorios (aprobado el 2026-12-21)

---

## Fase 3: Cierre

### T11: Limpieza del menú y de la demo

**Descripción:** Dejar el menú en el orden Sobre mí, Publicaciones, Proyectos, Docencia, Repositorios, CV (desde la decisión 12: Sobre mí, Publicaciones, Proyectos, En curso, Experiencia, Docencia, Repositorios, CV). Ocultar o excluir blog, libros, dropdown y demás páginas de ejemplo. Revisar textos fijos que hayan quedado en inglés.

**Criterios de aceptación:**

- [x] El menú tiene exactamente las 6 secciones, en ese orden
- [x] Con la decisión 12 de la spec el menú pasa a 8 secciones: Sobre mí, Publicaciones, Proyectos, En curso, Experiencia, Docencia, Repositorios, CV (verificado en el sitio publicado, más el selector English)
- [x] Una búsqueda en el sitio (ctrl+k) de "Einstein", "al-folio" o "lorem" no devuelve contenido de demostración
- [x] `README.md` del repositorio describe el sitio y cómo actualizarlo

**Verificación:**

- [x] Recorrido del menú en escritorio y a 375 px (automatizado con Playwright, ver T12)

**Dependencias:** T4–T10 · **Archivos:** `_pages/*.md` (frontmatter `nav`), `_config.yml`, `README.md` · **Tamaño:** M

**Registro (2026-12-21):** en el sitio publicado el menú es Sobre mí, Publicaciones, Proyectos, Docencia, Repositorios, CV; `/blog/`, `/people/`, `/books/` y `/plugins/` dan 404. El índice del buscador (`search-data.js`) no tiene contenido de la demo: "al-folio" solo aparece en el crédito del pie y "medium" en el script `medium-zoom`. El correo ya no aparece en ningún HTML ni en el buscador; en el inicio sale como enlace protegido (`al-email-protect`). Falta el recorrido manual en móvil.

### T12: Verificación final

**Descripción:** Pasar todos los checks de la spec y cotejar el contenido.

**Criterios de aceptación:**

- [x] Workflows de Prettier y de enlaces rotos (lychee) en verde
- [x] Lighthouse del inicio: Rendimiento ≥ 85, Accesibilidad ≥ 90, Buenas prácticas ≥ 90, SEO ≥ 90
- [x] Se ve bien a 375 px de ancho y en tema oscuro
- [x] Ninguna página contiene el teléfono
- [x] El estado de los 9 criterios de éxito de la spec anotado en este archivo

**Verificación:**

- [x] `npx prettier . --check` sin cambios pendientes
- [x] `gh run list --limit 5` sin fallos
- [x] Informe de Lighthouse guardado en el registro de la tarea

**Dependencias:** T11 · **Archivos:** los que haya que corregir · **Tamaño:** S

**Registro (2026-12-21):**

- Workflows del último push en verde: Deploy site, Render a CV, Prettier, CodeQL, Upgrade contract checks, Check for broken links on site (lychee) y pages-build-deployment. `npx prettier . --check` sin cambios.
- Lighthouse 12 del inicio publicado (Edge headless):
  - Móvil: Rendimiento 94, Accesibilidad 92, Buenas prácticas 96, SEO 100.
  - Escritorio: Rendimiento 100, Accesibilidad 92, Buenas prácticas 100, SEO 100.
  - Avisos que vienen del tema (V1 no toca estilos): contraste del texto gris "N more authors" (3,84:1) y enlaces del pie sin subrayado. La foto se sirve en 400 px para 382 px en pantalla.
- 375 px, tema claro y oscuro, en las 8 páginas: ninguna se desborda a lo ancho (`scrollWidth` = `clientWidth`) y el tema oscuro se aplica en todas. La tabla de Proyectos queda en un contenedor `table-responsive` con desplazamiento propio (27 px de más).
- Sin teléfono, sin correo en texto plano ni `mailto:` y sin rutas de `spec/` o `tasks/` en las 8 páginas, `search-data.js`, `feed.xml` y `sitemap.xml`.
- Hallazgo: el commit del PDF que hace "Render a CV" no disparaba Deploy site, así que el PDF publicado quedaba atrasado un cambio. Se agregó a `deploy.yml` un disparador `workflow_run` tras "Render a CV" exitoso (pendiente de push).

**Criterios de éxito de la spec:**

1. Sitio nuevo en línea y repositorio anterior eliminado: cumple.
2. Menú de 8 secciones (decisión 12) y sin contenido de demostración: cumple.
3. 17 publicaciones por año, con DOI y nombre resaltado: cumple.
4. CV con todas las secciones y PDF válido: cumple; el PDF publicado se actualiza con el push del arreglo de `deploy.yml`.
5. Inicio con foto, bio, noticias, seleccionadas e íconos (Scholar, ORCID, ResearchGate, CvLAC, LinkedIn, GitHub): cumple. El correo va como enlace protegido en el texto, no como ícono (ver T4).
6. Sin teléfono en páginas ni PDF: cumple.
7. Bien a 375 px y en tema oscuro: cumple.
8. Checks de "Pruebas y verificación": cumplen.
9. Versión en inglés: cumple (T13 y T14, publicada el 2026-12-21).

### T13: Base bilingüe (español e inglés) y textos fijos

**Descripción:** Se hace al final, con la versión en español publicada y aprobada (decisiones 10 y 11 de la spec). Montar la base para que el sitio se lea en español y en inglés, con selector de idioma, y resolver los textos fijos que la plantilla deja en inglés.

**Criterios de aceptación:**

- [x] Inventario de textos fijos en inglés (página CV: "Experience", "Education", "Contact Information", "Present"; otros que aparezcan)
- [x] Prueba de `jekyll-polyglot` en una rama aparte: build en verde, publicaciones, CV y buscador funcionando en `/` y en `/en/`, y tiempo de build anotado. Si falla, se usa la alternativa sin plugin (páginas en `/en/`)
- [x] El usuario aprueba el enfoque (y el cambio en `Gemfile` y `_config.yml`, si hay plugin) antes de pasarlo a `main`
- [x] Selector "Español / English" en el menú, en todas las páginas
- [x] La versión en español sigue en `/` sin cambios de contenido ni de rutas

**Verificación:**

- [x] Build de CI en verde
- [x] El selector cambia de idioma en cada página y vuelve a la misma página en el otro idioma (verificado en el build local, incluidas las fichas de proyectos)

**Dependencias:** Punto de control final · **Archivos:** `_config.yml`, `Gemfile`, `Gemfile.lock` y los que indique el enfoque · **Tamaño:** M

### T14: Contenido en inglés

**Descripción:** Traducir al inglés el contenido aprobado en español: bio e intereses, noticias, fichas y listas de proyectos, Docencia, Repositorios y CV (página y PDF).

**Criterios de aceptación:**

- [x] Todas las secciones del menú (8) tienen versión en inglés, traducida del texto en español aprobado, sin datos nuevos
- [x] Los títulos de las publicaciones quedan en su idioma original; los textos de la página de publicaciones, en inglés
- [x] CV en inglés: segundo archivo de RenderCV y su PDF, sin teléfono y sin correo en texto plano
- [x] El correo sigue protegido también en la versión en inglés

**Verificación:**

- [x] Build de CI y "Render a CV" en verde
- [x] Recorrido en inglés en el sitio publicado: 8 secciones, fichas, selector y `lang` correctos
- [x] Revisión del usuario del texto en inglés (aprobado el 2026-12-21; "lecturer" cambiado a "Professor" y "Full-Time Professor")

**Dependencias:** T13 · **Archivos:** páginas, `_news/`, `_projects/`, `_data/` (CV en inglés) según el enfoque de T13 · **Tamaño:** L

**Registro T13 y T14 (2026-12-21):**

- Prueba de `jekyll-polyglot` 1.14.0 en la rama `t13-polyglot` (worktree aparte), compilando en Docker con Ruby 3.3.5 como el CI: unos 5 s, 26 páginas por idioma. La versión en español queda idéntica a `main` salvo el enlace "English" y los textos fijos del CV.
- Decisiones del usuario: selector sobrescribiendo el menú del tema (en vez de enlaces sin tocar layouts, que dejaban carpetas `https:` de más) y plugin aprobado.
- 4 overrides registrados en `.al-folio-overrides.yml`; `al-folio upgrade audit` sin hallazgos.
- CV: secciones "Experiencia"/"Educación" en español también en el PDF; "present" sale como "actualidad". En `/en/`, polyglot fusionaba el CV en inglés con el español (secciones duplicadas): el override toma `site.data.en.cv`.
- Traducción hecha por 4 agentes y unificada (programas, premio, MEN, título del proyecto LLM). Sin datos nuevos.
- Verificado en el build local: menú y selector en las 52 páginas, 8 fichas en inglés sin duplicados, noticias y publicaciones en inglés, sin teléfono, sin correo en texto plano ni `mailto:` en ningún idioma, Prettier en verde.
- Pendiente tras el push: CI en verde, PDF en inglés generado por el workflow, recorrido en el sitio publicado y revisión del texto en inglés por el usuario.
- Detalle menor de la plantilla: la página individual de cada noticia toma su título del nombre del archivo ("2021 Premios"), en ambos idiomas.

### Punto de control final

- [x] Los 9 criterios de éxito de la spec se cumplen (2026-12-21: sitio bilingüe publicado; PDF en español e inglés sin teléfono ni correo)
- [x] Aprobación del usuario del sitio en español (2026-12-21)

## Limpieza (2026-12-21)

A pedido del usuario se quitó todo lo que solo sirve para mantener la plantilla al-folio (pruebas visuales, workflows de imagen Docker, releases, star history, TOCs, badge de Lighthouse, citas automáticas, configuración de Copilot/Codex/Gemini/devcontainer, plantillas de issues y PR, catálogo de plugins, datos de demostración de citas y coautores) y las dependencias npm de pruebas. Se verificó con un build local en Docker: 52 páginas, auditoría de al-folio sin hallazgos (con LF), Prettier en verde. El README tiene la sección "Mantenimiento" con cómo actualizar contenido y tema.

## Siguiente: V2

Lo pendiente para V2 (backlog, revisión manual y mejoras menores) está en [v2.md](v2.md).
