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

## Datos personales

- No se publican teléfono ni dirección. La carpeta `spec/insumos/` (CV original con teléfono) está en `.gitignore` y nunca se sube.
- **Correo:** va solo en `_pages/about.md` con `{% al_email_protect_link "…" %}`, que lo publica partido y lo copia al portapapeles al hacer clic. No se pone en `_data/socials.yml` ni en `_data/cv.yml`, porque desde ahí la plantilla lo publica sin protección.

## Documentación del proyecto

- `spec/SPEC.md`: qué se construye, decisiones y criterios de éxito.
- `tasks/plan.md` y `tasks/todo.md`: plan de trabajo y estado de cada tarea.
- `AGENTS.md` y `docs/`: guía técnica de la plantilla al-folio v1.

## Licencia

La plantilla al-folio se distribuye con licencia MIT (ver `LICENSE`). El contenido del sitio (textos, foto, CV) es de Julián A. Quimbayo.
