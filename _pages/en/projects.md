---
layout: page
title: Projects
permalink: /projects/
description: Research projects, software registrations and process innovations.
nav: true
nav_order: 2
display_categories: [research, registered software]
horizontal: false
lang: en
---

These are the pages for some research projects and software registrations. Below is the full list of projects, registrations and innovations.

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

## Research and outreach projects

Full list of the 14 projects, from most recent to oldest.

| Project                                                                                                                                                                   | Type                                     | Dates                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------ |
| [Construction and evaluation of an LLM for adaptive Python tutoring with dynamic scaffolding]({{ '/projects/llm-tutoria-python/'                                          | relative_url }})                         | Research, development and innovation | February 2026 – ongoing      |
| [Ensemble model to predict barriers affecting the quality of life of adults with disabilities]({{ '/projects/ensamble-barreras-discapacidad/'                             | relative_url }})                         | Research, development and innovation | January 2025 – November 2025 |
| Disruptive innovation in teaching planning with emerging technologies                                                                                                     | Research, development and innovation     | January 2025 – November 2025         |
| [Academic performance prediction model to identify students at high risk of dropping out of programming courses]({{ '/projects/prediccion-abandono-programacion/'         | relative_url }})                         | Research and development             | January 2024 – November 2024 |
| [Tiny Machine Learning: prediction models of physicochemical variables for small-scale producers in the fish farming sector]({{ '/projects/tiny-ml-piscicola/'            | relative_url }})                         | Research and development             | January 2023 – December 2023 |
| STEAM in programming fundamentals with technical upper-secondary students through a technology platform                                                                   | Research and development                 | January 2023 – November 2023         |
| [Mobile application for the conservation and self-care of spiders and scorpions: the case of Institución Educativa Aipecito-Huila]({{ '/projects/biteapp/'                | relative_url }})                         | Research, development and innovation | January 2022 – December 2022 |
| Data analysis method for automating the assessment of academic achievement in mirror classes as an internationalization strategy                                          | Research and development                 | January 2022 – December 2022         |
| Design and implementation of a strategy to measure technology appropriation in adults and older adults (Agencia Cultural del Banco de la República, with ML)              | Research and development                 | January 2022 – December 2022         |
| Educational transformation through digital literacy for students of IE Roberto Durán Alvira (Vegalarga, armed conflict)                                                   | Outreach and social responsibility (STI) | March 2021 – November 2021           |
| Methodological and didactic design for incorporating ICT at the Mercedes Perdomo de Liévano children's shelter                                                            | Outreach and social responsibility (STI) | March 2021 – September 2021          |
| [Monitoring and characterization of fish farming systems for efficient and sustainable production by small-scale producers]({{ '/projects/monitoreo-sistemas-piscicolas/' | relative_url }})                         | Research, development and innovation | April 2019 – December 2021   |
| Development of a web application for student tracking and dropout at Corhuila (SPACOR)                                                                                    | Research, development and innovation     | February 2018 – November 2018        |
| Design of a basic financial and administrative management model for commercial microenterprises in commune 5 of Ibagué                                                    | Research, development and innovation     | February 2016 – November 2016        |

## Software registrations

- [Health Access Bridge-Backend Predictive API]({{ '/projects/health-access-bridge/' | relative_url }}). Colombia, 2025.
- **UH Sistema Académico.** Colombia, 2024. Authors: Julián Andrés Quimbayo Castro, Álvaro Hernán Alarcón López, Cindy Liliana Vargas Duque and Edisney García Perdomo. Web platform for academic management: users (professors and students), courses, activities and assessments, with a permissions and roles system, automatic backups, security protocols and support for multiple simultaneous users.
- [Multiplatform information system for monitoring and predicting physicochemical water variables in fish farming processes in southern Huila]({{ '/projects/sistema-multiplataforma-piscicola/' | relative_url }}). Colombia, 2022.
- [BITEAPP]({{ '/projects/biteapp/' | relative_url }}). Colombia, contract/registration 280.

## Business process and procedure innovation

1. **Efficlerck web application (Clínica UROS S.A.S.).** Colombia, 2025. A tool to optimize, centralize and standardize the institutional recording of overtime control, approval and contingencies.
2. **Digital support system for technical data sheet management (CEMINSUMOS SAS).** Colombia, 2025.
3. **Design of a corporate intranet to optimize internal processes (IT Management Zomac SAS).** Colombia, 2024. Sector: software development and IT services.
4. **PlanTime.** Colombia, 2022. Sector: recreational, cultural, artistic and sports products and services.
5. **Company digitalization.** Colombia, 2022.
6. **G Suite administration and corporate email migration.** Colombia, 2021. Sector: IT systems consulting.
7. **News platform.** Colombia, 2021.
8. **Web development of an online sales system.** Colombia, 2020. Sector: software development.
