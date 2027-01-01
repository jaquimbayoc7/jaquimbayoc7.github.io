# Plan: posicionamiento (SEO) del sitio

Fecha: 2026-12-22. Sale de una auditoría del sitio publicado y de una investigación en fuentes oficiales (Google Search Central, jekyll-polyglot, al-folio-core). Todavía no se ha cambiado nada.

## Diagnóstico

Lo que ya está bien:

- canonical por página;
- `<html lang>` correcto en español y en inglés;
- robots.txt abierto, con el sitemap declarado;
- `description` propia en casi todas las secciones;
- Lighthouse SEO 100/100.

Lo que falta:

| #   | Problema                                                                                                                                       | Evidencia                                                                                       | Impacto |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------- |
| 1   | No hay `hreflang` ni `x-default` en `<head>`. El único hreflang es el del enlace "English" del menú, que no cuenta para SEO.                   | head.liquid de al_folio_core solo emite canonical; no usa `{% I18n_Headers %}` de polyglot      | Alto    |
| 2   | El sitemap no trae URLs `/en/`.                                                                                                                | `sitemap.xml` está en `exclude_from_localization` (`_config.yml:714`)                           | Alto    |
| 3   | `/en/` muestra la description y las keywords en español.                                                                                       | `_pages/en/about.md` no tiene `description`; las keywords vienen del sitio en todas las páginas | Alto    |
| 4   | `about.md`, `news.md`, `en/news.md` y las noticias repiten la descripción del sitio.                                                           | front matter sin `description`                                                                  | Medio   |
| 5   | Las 8 noticias (es y en) salen con título del nombre de archivo ("2025 Icai") y están en el sitemap.                                           | `_news/*.md` sin `title`                                                                        | Medio   |
| 6   | Sin Open Graph, Twitter ni JSON-LD: al compartir no sale vista previa.                                                                         | `serve_og_meta: false`, `serve_schema_org: false`, `og_image` vacío (`_config.yml:113-115`)     | Medio   |
| 7   | Search Console y Bing no están verificados.                                                                                                    | IDs vacíos (`_config.yml:132-133`) y `enable_*_verification: false` (`_config.yml:468-469`)     | Medio   |
| 8   | El nombre no es igual en todas partes: sitio "Julián A. Quimbayo", publicaciones "Quimbayo-Castro", LinkedIn y ResearchGate "Quimbayo Castro". | `_config.yml:6-8`                                                                               | Medio   |
| 9   | Los enlaces a tus propios perfiles llevan `nofollow`.                                                                                          | `_config.yml:427-431` (jekyll-link-attributes)                                                  | Bajo    |
| 10  | La foto tiene `alt="prof_pic.jpg"`.                                                                                                            | layout `about` del gem                                                                          | Bajo    |

## Decisiones pendientes (del usuario, antes de empezar)

- [ ] **Nombre canónico:** ¿"Julián A. Quimbayo Castro", otra forma, o se deja como está? "Andrés" no aparece en el CV cargado, pero sí en los metadatos de IEEE de las ponencias de AmITIC 2026 ("Julián Andrés Quimbayo Castro", por ejemplo doi:10.1109/AMITIC71172.2026.11852499). Aun así, se publica solo si el usuario lo confirma.
- [ ] **Noticias:** ¿se les pone `title` y `description` (recomendado), o se sacan del sitemap con `sitemap: false`?
- [ ] **hreflang:** ¿un `sitemap.xml` propio con `xhtml:link` (recomendado: no toca layouts ni gems), o un quinto override de `_includes/head.liquid` con `{% I18n_Headers %}`?
- [ ] Aprobar los cambios de `_config.yml` de la fase 2.

## Fase 1: contenido (front matter, en español y en inglés)

- [ ] `description` y `keywords` en inglés en `_pages/en/about.md`; `description` en `_pages/about.md`.
- [ ] `description` en `_pages/news.md` y `_pages/en/news.md`.
- [ ] Noticias en `_news/` y `_news/en/`: `title` y `description`, o `sitemap: false`, según lo que se decida. Esto cierra también la "mejora menor" de [v2.md](v2.md).
- [ ] Si se aprueba el nombre canónico, ponerlo en `_config.yml` (`last_name` o `middle_name`) o en el texto de `about.md`, en los dos idiomas.

## Fase 2: `_config.yml`

- [ ] `serve_og_meta: true`, `serve_schema_org: true` y `og_image: /assets/img/prof_pic.jpg`.
- [ ] `external_links.exclude` con los dominios de tus perfiles (Scholar, ORCID, LinkedIn, ResearchGate, GitHub, CvLAC), para quitarles el `nofollow`.
- [ ] Revisar en el HTML publicado si `og:locale` sale como "es" también en `/en/`. Si sale así, anotarlo: arreglarlo pide un override.

## Fase 3: tareas del usuario, fuera del repo

- [ ] Search Console: crear una propiedad de tipo "prefijo de URL" para `https://jaquimbayoc7.github.io`, copiar el código del meta tag y pasarlo. Se pone en `google_site_verification` y `enable_google_verification: true`.
- [ ] Después de publicar: enviar `https://jaquimbayoc7.github.io/sitemap.xml` y pedir la indexación de `/` y `/en/` con "Inspeccionar URL".
- [ ] Bing Webmaster: importar el sitio desde Search Console.
- [ ] Poner la URL del sitio en ORCID (Websites), Google Scholar (página de inicio), LinkedIn (Contacto → Sitio web), el perfil de GitHub, ResearchGate, CvLAC y los perfiles docentes de Universidad Central y CUN, si lo permiten.
- [ ] Usar el mismo nombre y la misma foto en todos esos perfiles.
- [ ] De paso, hacer la revisión manual de [v2.md](v2.md): confirmar que los iconos de ORCID, ResearchGate y LinkedIn abren el perfil correcto.

## Fase 4: sitemap bilingüe con hreflang

- [ ] Crear un `sitemap.xml` propio en la raíz: una plantilla Liquid con las URLs en español y en inglés, y `xhtml:link rel="alternate"` hreflang `es`, `en` y `x-default` entre cada par.
- [ ] Verificar que jekyll-sitemap respeta el archivo existente. Si no lo respeta, decidir con el usuario si se quita el gem; en ese caso se quita de `Gemfile` y de `_config.yml`.
- [ ] Revisar que `sitemap.xml` siga en `exclude_from_localization` y que `robots.txt` lo siga apuntando.

## Verificación

Ruby no está instalado en este equipo, así que no se puede construir el sitio aquí. Al cerrar cada fase:

1. Commit local. El usuario hace el push.
2. CI en verde: Deploy site y Prettier.
3. Revisar el HTML publicado con curl:
   - `og:` y `application/ld+json` presentes;
   - `/en/` con su descripción en inglés;
   - títulos de noticias correctos;
   - el sitemap con URLs `/en/` y hreflang.
4. Validar con la prueba de resultados enriquecidos de Google y con Lighthouse SEO.

## Descartado, con su motivo

- **jekyll-seo-tag:** duplica `title`, `description`, canonical y OG con `metadata.liquid` del tema.
- **Retocar `meta keywords`:** Google la ignora.
- **`rel="me"`:** no es señal para Google.
- **Páginas por artículo con `citation_*` para Scholar:** los artículos ya están indexados por las editoriales y exigiría layouts nuevos.
- **JSON-LD `ProfilePage` o `Person` completo, y alt de la foto:** piden overrides del tema y aportan poco. Se pueden retomar después.
- **IndexNow:** solo sirve para Bing y otros, no para Google; poco valor para un sitio de este tamaño.
