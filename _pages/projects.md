---
layout: page
title: Proyectos
permalink: /projects/
description: Proyectos de investigación, registros de software e innovaciones de proceso.
nav: true
nav_order: 3
display_categories: [investigación, software registrado]
horizontal: false
---

Estas son las fichas de algunos proyectos de investigación y registros de software. Debajo está la lista completa de proyectos, registros e innovaciones.

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category | slugify: "latin" }}" href=".#{{ category | slugify: "latin" }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>

## Proyectos de investigación y extensión

Lista completa de los 14 proyectos, del más reciente al más antiguo.

| Proyecto                                                                                                                                                                                      | Tipo                                   | Fechas                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ----------------------------- |
| [Construcción y evaluación de un LLM para tutoría adaptativa en Python con andamiaje dinámico]({% link _projects/llm-tutoria-python.md %})                                                    | Investigación, desarrollo e innovación | Febrero 2026 – en curso       |
| [Modelo de ensamble para predecir barreras que afectan la calidad de vida en personas adultas con discapacidad]({% link _projects/ensamble-barreras-discapacidad.md %})                       | Investigación, desarrollo e innovación | Enero 2025 – noviembre 2025   |
| Innovación disruptiva en la planificación docente con tecnologías emergentes                                                                                                                  | Investigación, desarrollo e innovación | Enero 2025 – noviembre 2025   |
| [Modelo de predicción del rendimiento académico para identificar estudiantes con alto riesgo de abandono en cursos de programación]({% link _projects/prediccion-abandono-programacion.md %}) | Investigación y desarrollo             | Enero 2024 – noviembre 2024   |
| [Tiny Machine Learning: modelos de predicción de variables fisicoquímicas para pequeños productores del sector piscícola]({% link _projects/tiny-ml-piscicola.md %})                          | Investigación y desarrollo             | Enero 2023 – diciembre 2023   |
| STEAM en fundamentos de programación con estudiantes de media técnica a través de plataforma tecnológica                                                                                      | Investigación y desarrollo             | Enero 2023 – noviembre 2023   |
| [Aplicación móvil para la conservación y autocuidado de arañas y escorpiones: caso Institución Educativa Aipecito-Huila]({% link _projects/biteapp.md %})                                     | Investigación, desarrollo e innovación | Enero 2022 – diciembre 2022   |
| Método de análisis de datos para la automatización del logro académico en clases espejo como estrategia de internacionalización                                                               | Investigación y desarrollo             | Enero 2022 – diciembre 2022   |
| Diseño e implementación de una estrategia de medición de apropiación tecnológica en adulto y adulto mayor (Agencia Cultural del Banco de la República, con ML)                                | Investigación y desarrollo             | Enero 2022 – diciembre 2022   |
| Transformación educativa a través de la alfabetización digital para estudiantes de la IE Roberto Durán Alvira (Vegalarga, conflicto armado)                                                   | Extensión y responsabilidad social CTI | Marzo 2021 – noviembre 2021   |
| Diseño metodológico y didáctico para la incorporación de TIC en el albergue infantil Mercedes Perdomo de Liévano                                                                              | Extensión y responsabilidad social CTI | Marzo 2021 – septiembre 2021  |
| [Monitoreo y caracterización de sistemas piscícolas para producción eficiente y sostenible de pequeños productores]({% link _projects/monitoreo-sistemas-piscicolas.md %})                    | Investigación, desarrollo e innovación | Abril 2019 – diciembre 2021   |
| Desarrollo de un aplicativo web de seguimiento y deserción para estudiantes de Corhuila (SPACOR)                                                                                              | Investigación, desarrollo e innovación | Febrero 2018 – noviembre 2018 |
| Diseño de un modelo básico de gestión financiera y administrativa para microempresas comerciales de la comuna 5 de Ibagué                                                                     | Investigación, desarrollo e innovación | Febrero 2016 – noviembre 2016 |

## Registros de software

- [Health Access Bridge-Backend Predictive API]({% link _projects/health-access-bridge.md %}). Colombia, 2025.
- **UH Sistema Académico.** Colombia, 2024. Autores: Julián Andrés Quimbayo Castro, Álvaro Hernán Alarcón López, Cindy Liliana Vargas Duque y Edisney García Perdomo. Plataforma web para la gestión académica: usuarios (profesores y alumnos), materias, actividades y evaluaciones, con sistema de permisos y roles, respaldos automáticos, protocolos de seguridad y soporte para múltiples usuarios simultáneos.
- [Sistema de información multiplataforma para monitorear y predecir las variables fisicoquímicas del agua en procesos piscícolas del sur del Huila]({% link _projects/sistema-multiplataforma-piscicola.md %}). Colombia, 2022.
- [BITEAPP]({% link _projects/biteapp.md %}). Colombia, contrato/registro 280.

## Innovación de proceso y procedimiento empresarial

1. **Aplicativo web Efficlerck (Clínica UROS S.A.S.).** Colombia, 2025. Herramienta para optimizar, centralizar y estandarizar el registro institucional de control, aprobación y contingencias de horas extras.
2. **Sistema de apoyo digital para gestión de fichas técnicas (CEMINSUMOS SAS).** Colombia, 2025.
3. **Diseño de una intranet corporativa para la optimización de procesos internos (IT Management Zomac SAS).** Colombia, 2024. Sector: desarrollo de programas (software) y prestación de servicios en informática.
4. **PlanTime.** Colombia, 2022. Sector: productos y servicios de recreación, culturales, artísticos y deportivos.
5. **Digitalización de la empresa.** Colombia, 2022.
6. **Administración de G Suite y migración de correos corporativos.** Colombia, 2021. Sector: consultoría en sistemas de informática.
7. **Plataforma de noticias.** Colombia, 2021.
8. **Desarrollo web de un sistema de ventas en línea.** Colombia, 2020. Sector: desarrollo de programas (software).
