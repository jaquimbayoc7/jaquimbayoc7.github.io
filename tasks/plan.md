# Plan de implementación: Sitio académico personal (V1)

Spec de origen: [spec/SPEC.md](../spec/SPEC.md)

## Resumen

Se reemplaza el repositorio `jaquimbayoc7.github.io` por uno nuevo creado desde la plantilla al-folio, que se publica en GitHub Pages. La plantilla ya trae el motor del sitio, así que el trabajo es de configuración y contenido. Primero se monta la base y se despliega con el contenido de demostración, que es el paso más riesgoso. Después se reemplaza una sección completa por tarea (inicio, publicaciones, CV, proyectos, docencia, repositorios) y al final se limpia y se verifica.

## Decisiones de arquitectura

- **Plantilla, no fork.** El repositorio se crea con `gh repo create --template alshedivat/al-folio`, como recomienda al-folio. Así queda una copia independiente, sin PRs accidentales al proyecto original.
- **La carpeta local ya existe.** Contiene `spec/`, `tasks/` y `CLAUDE.md`, que no están en la plantilla. Por eso se hace `git init` y se trae `main` del remoto, en vez de `git clone`, para no chocar con los archivos existentes.
- **`spec/insumos/` nunca se sube.** El CV original en PDF trae el teléfono. Va en `.gitignore` antes del primer commit propio.
- **Desplegar temprano.** El primer push sale con el contenido de demostración y solo `_config.yml` ajustado. Así se comprueban Actions, permisos y Pages antes de invertir en contenido.
- **Una sección por tarea.** Cada tarea deja una página completa y publicada (contenido, datos y menú), no capas sueltas.
- **El tema no se toca.** En V1 no se modifican layouts, estilos ni versiones de gems.
- **Cada push se confirma con el usuario** (límite "Preguntar antes" de la spec).

## Grafo de dependencias

```
T1 Herramientas y respaldo
 └── T2 Repositorio nuevo y carpeta local
      └── T3 Configuración base y primer despliegue
           ├── T4 Inicio (bio, foto, redes)
           │    └── T5 Noticias
           ├── T6 Publicaciones ──┐
           ├── T7 CV ─────────────┤ (T4 usa publicaciones seleccionadas de T6)
           ├── T8 Proyectos       │
           ├── T9 Docencia        │
           └── T10 Repositorios   │
                └── T11 Limpieza del menú y de la demo (después de T4–T10)
                     └── T12 Verificación final
```

T6 a T10 son independientes entre sí; pueden ir en paralelo o en cualquier orden una vez exista T3.

## Lista de tareas

Detalle, criterios de aceptación y verificación en [todo.md](todo.md).

### Fase 1: Base

- [x] T1: Verificar herramientas y respaldar el repositorio actual
- [x] T2: Eliminar el repositorio viejo, crear el nuevo desde la plantilla y conectar la carpeta local
- [x] T3: Configuración base de `_config.yml` y primer despliegue

### Punto de control 1

- [ ] `https://jaquimbayoc7.github.io` sirve al-folio (aún con demo) y el workflow "Deploy site" está en verde

### Fase 2: Contenido

- [x] T4: Página de inicio (bio, foto, intereses, redes)
- [x] T5: Noticias
- [x] T6: Publicaciones
- [x] T7: CV con PDF

### Punto de control 2

- [ ] Inicio, publicaciones y CV con contenido real, sin teléfono, revisados por el usuario

- [x] T8: Proyectos
- [x] T9: Docencia
- [x] T10: Repositorios

### Punto de control 3

- [ ] Todas las secciones del menú con contenido real, revisadas por el usuario

### Fase 3: Cierre

- [x] T11: Limpieza del menú y del contenido de demostración
- [x] T12: Verificación final (Prettier, enlaces, Lighthouse, móvil, tema oscuro, cotejo con el CV)
- [ ] T13: Base bilingüe (español e inglés), selector de idioma y textos fijos (al final, con el producto aprobado)
- [ ] T14: Contenido en inglés (bio, noticias, proyectos, docencia, repositorios, CV y PDF)

### Punto de control final

- [ ] Se cumplen los 9 criterios de éxito de la spec

## Riesgos y mitigaciones

| Riesgo                                                                     | Impacto | Mitigación                                                                                                                   |
| -------------------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `gh` no tiene el permiso `delete_repo`                                     | Medio   | `gh auth refresh -h github.com -s delete_repo` en T1; si no, se borra desde Settings del repositorio en la web               |
| El primer despliegue falla por permisos de Actions o Pages                 | Alto    | Se hace en T3 con la demo, antes del contenido. Pasos: permisos "Read and write" en Actions y Pages desde la rama `gh-pages` |
| No hay Docker/WSL2 para la vista local                                     | Medio   | Se valida con el build de CI y el sitio publicado. Opcional: Ruby local con `bundle exec jekyll serve`                       |
| `lang: es` no traduce todos los textos fijos del tema                      | Bajo    | Se revisa en T11; lo que no se traduzca se queda en inglés o se ajusta solo en `_config.yml` y páginas propias               |
| Datos de publicaciones incompletos (2 entradas de 2025 sin venue completo) | Bajo    | Se publican con lo que dice el CV; se marcan para que el usuario complete DOI o enlace                                       |
| Subir por error el CV original con el teléfono                             | Alto    | `.gitignore` en T2 y revisión de `git status` antes de cada commit                                                           |
| El nombre aparece de varias formas en los autores                          | Bajo    | `scholar.last_name` y `first_name` con todas las variantes; se revisa en T6                                                  |

## Preguntas abiertas

Ninguna que bloquee. Se confirman en los puntos de control: la lista de repositorios destacados y la voz de la bio (por ahora, primera persona).
