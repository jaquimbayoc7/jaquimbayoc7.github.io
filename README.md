# Sitio académico de Julián A. Quimbayo

Código fuente de [jaquimbayoc7.github.io](https://jaquimbayoc7.github.io): perfil, publicaciones, proyectos, docencia, repositorios y CV de Julián A. Quimbayo, docente de posgrado en analítica de datos e inteligencia artificial.

El sitio está hecho con [Jekyll](https://jekyllrb.com/) y la plantilla [al-folio](https://github.com/alshedivat/al-folio) v1. La plantilla funciona con gems versionados: los layouts, estilos y scripts viven en esos gems, no en este repositorio. Aquí solo hay contenido y configuración.

## Dónde se edita cada cosa

| Quiero cambiar…                   | Archivo                                                                   |
| --------------------------------- | ------------------------------------------------------------------------- |
| Bio, intereses, foto, contacto    | `_pages/about.md`, `assets/img/prof_pic.jpg`                              |
| Íconos de perfiles académicos     | `_data/socials.yml` (el correo no va aquí: ver "Correo" abajo)            |
| Noticias del inicio               | `_news/` (un archivo `.md` por noticia)                                   |
| Publicaciones                     | `_bibliography/papers.bib` (`selected = {true}` las muestra en el inicio) |
| Proyectos                         | `_projects/` (una ficha por proyecto) y `_pages/projects.md` (listas)     |
| Docencia                          | `_pages/teaching.md`                                                      |
| Repositorios destacados           | `_data/repositories.yml`                                                  |
| CV (página y PDF)                 | `_data/cv.yml` (formato [RenderCV](https://docs.rendercv.com))            |
| Nombre, descripción, idioma, menú | `_config.yml` y el frontmatter (`nav`, `nav_order`) de cada página        |

## Español e inglés

El sitio se lee en español (`/`) y en inglés (`/en/`) con [jekyll-polyglot](https://github.com/untra/polyglot). El enlace "English / Español" del menú lleva a la misma página en el otro idioma.

- Cada traducción es un archivo con `lang: en` y el **mismo `permalink`** que el original: `_pages/en/`, `_news/en/` y `_projects/en/`. Si una página no tiene traducción, en `/en/` se muestra la versión en español.
- El CV en inglés está en `_data/en/cv.yml`; el workflow **Render a CV** genera `Julian_Quimbayo_CV_en.pdf`. Los textos fijos de la página CV salen de `_data/cv_labels.yml`.
- En las traducciones, enlaza a otras páginas con `{{ '/ruta/' | relative_url }}`, no con `{% link %}`: en la versión inglesa polyglot reemplaza el documento en español y `{% link %}` falla.
- Al cambiar un texto en español, actualiza también su traducción.

### Archivos del tema sobrescritos

Para el selector de idioma y el CV bilingüe se sobrescribieron 4 plantillas de los gems (registradas en `.al-folio-overrides.yml`):

- `_includes/header.liquid` (de `al_folio_core` 1.0.15): selector de idioma.
- `_includes/cv/render.liquid`, `experience.liquid` y `education.liquid` (de `al_folio_cv` 1.0.2): textos fijos por idioma y CV en inglés.

Al subir la versión de esos gems, ejecuta `bundle exec al-folio upgrade audit`: avisa si la plantilla original cambió. En ese caso, copia la nueva y repón solo los bloques marcados con el comentario "Override local".

## Cómo se publica

Cada push a `main` ejecuta el workflow **Deploy site**, que construye el sitio y lo deja en la rama `gh-pages`. GitHub Pages sirve esa rama. No edites `gh-pages` a mano.

Cuando cambia `_data/cv.yml`, el workflow **Render a CV** genera de nuevo el PDF en `assets/rendercv/rendercv_output/Julian_Quimbayo_CV.pdf` y lo sube a `main`. Después de ese commit automático, haz `git pull` antes de seguir trabajando.

Los workflows que usan Ruby están fijados a `ubuntu-24.04`, porque `ubuntu-latest` (26.04) no tiene Ruby 3.3.5 para `ruby/setup-ruby`.

## Vista local

Con Docker Desktop (WSL2) abierto:

```bash
docker compose up
```

El sitio queda en <http://localhost:8080>. Sin Docker, con Ruby instalado:

```bash
bundle install
bundle exec jekyll serve
```

Antes de subir cambios, revisa el formato:

```bash
npm ci
npx prettier . --check
```

## Mantenimiento

**Actualizar contenido** (lo más común): edita los archivos de la tabla de arriba, revisa con `npx prettier . --check` y haz push. Si cambias algo en español, cambia también su traducción en inglés. Si cambias el CV, haz `git pull` después del push: el workflow sube los PDF con un commit propio.

**Actualizar el tema** (al-folio v1 y sus gems):

1. Sube la versión del gem en `Gemfile` (están fijadas con `=`), corre `bundle update <gem>` y haz commit del `Gemfile.lock`.
2. Ejecuta `bundle exec al-folio upgrade audit` (también corre en CI con el workflow **Upgrade contract checks**). Si marca un override cambiado, revisa con `bundle exec al-folio upgrade overrides diff <ruta>`, repón el bloque "Override local" y acepta con `bundle exec al-folio upgrade overrides accept <ruta>`.
3. Revisa el sitio en local (Docker) o en el build de CI antes de publicar.

**Workflows que se dejaron:** Deploy site, Render a CV, Prettier (`prettier.yml`, `prettier-html.yml`), enlaces rotos (`broken-links.yml`, `broken-links-site.yml`), accesibilidad (`axe.yml`), CodeQL y Upgrade contract checks.

**Lo que se quitó de la plantilla** (no hace falta para este sitio; se puede recuperar de [alshedivat/al-folio](https://github.com/alshedivat/al-folio) si algún día se necesita): pruebas y capturas visuales de la plantilla (`test/`, `readme_preview/`, `lighthouse_results/`), workflows de imagen Docker, releases, star history, TOCs y badge de Lighthouse, configuración para Copilot/Codex/Gemini/devcontainer, plantillas de issues y PR, catálogo de plugins y los datos de demostración de citas y coautores. El workflow de citas automáticas de Google Scholar (`update-citations.yml`) quedó para la V2; su script sigue en `bin/update_scholar_citations.py`.

## Datos personales

- No se publican teléfono ni dirección. La carpeta `spec/insumos/` (CV original con teléfono) está en `.gitignore` y nunca se sube.
- **Correo:** va solo en `_pages/about.md` con `{% al_email_protect_link "…" %}`, que lo publica partido y lo copia al portapapeles al hacer clic. No se pone en `_data/socials.yml` ni en `_data/cv.yml`, porque desde ahí la plantilla lo publica sin protección.

## Documentación del proyecto

- `spec/SPEC.md`: qué se construye, decisiones y criterios de éxito.
- `tasks/plan.md` y `tasks/todo.md`: plan de trabajo y estado de cada tarea.
- `AGENTS.md` y `docs/`: guía técnica de la plantilla al-folio v1.

## Licencia

La plantilla al-folio se distribuye con licencia MIT (ver `LICENSE`). El contenido del sitio (textos, foto, CV) es de Julián A. Quimbayo.
