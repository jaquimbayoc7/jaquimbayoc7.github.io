# Sitio académico de Julián A. Quimbayo (jaquimbayoc7.github.io)

Proyecto independiente: sitio personal en GitHub Pages con Jekyll y la plantilla al-folio. No tiene relación con CasberAI.

Antes de trabajar, lee:

- [spec/SPEC.md](spec/SPEC.md): qué se construye, límites y criterios de éxito.
- [tasks/plan.md](tasks/plan.md) y [tasks/todo.md](tasks/todo.md): plan y siguiente tarea sin marcar.

Al terminar una tarea, márcala en `tasks/todo.md`.

Reglas que no cambian:

- `spec/insumos/` nunca se sube: el CV original en PDF trae el teléfono. Revisa `git status` antes de cada commit.
- No se publican teléfono ni dirección. El correo va protegido contra bots.
- Todo dato publicado se coteja contra el CV y la sección "Decisiones" de la spec. Nada se inventa.
- Cada `git push` y cada cambio en la configuración de GitHub se confirma con el usuario.
- No se tocan layouts, estilos ni versiones de gems del tema sin confirmarlo con el usuario. Los 4 overrides de `_includes/` (selector de idioma y CV bilingüe) ya están aprobados y registrados en `.al-folio-overrides.yml`; ver "Mantenimiento" en el README. No se edita la rama `gh-pages`.
- Idioma del sitio y de la documentación: español (Colombia). El sitio también tiene versión en inglés en `/en/` (jekyll-polyglot): todo cambio de contenido en español se refleja en su traducción.

Agent skills (plugin `agent-skills@addy-agent-skills`, instalado a nivel de usuario): `/build` para ejecutar las tareas de `tasks/todo.md`, frontend-ui-engineering y `/a11y` para revisar páginas, `/webperf` para Lighthouse en T12.

Guía técnica de la plantilla al-folio v1 (rutas que pertenecen a los gems, comandos validados, fallas silenciosas). En este sitio `baseurl` va vacío, no `/al-folio`:

@AGENTS.md
