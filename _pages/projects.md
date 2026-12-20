---
layout: page
title: projects
permalink: /projects/
description:
nav: true
nav_order: 2
display_categories: []
horizontal: false
# The card text and order belong to this page. The full project articles keep their own titles and introductions.
cards:
  - url: /projects/fncad/
    title: FnCAD (current)
    summary: I built Fermi Electron CAD, a 2D semiconductor device simulator, from scratch in Python. I use it to see where current flows, where electrons gain energy and how silicon and GaN devices heat up.
  - url: /projects/3ghz-front-end/
    title: 3.0 GHz FRONT-END BOARD (current)
    summary: I’m designing the preamp and class AB power amplifier for a 3 GHz radar at MSU. Our goal is to detect drones with a low radar cross section at 300 m.
  - url: /projects/8_capstone/
    title: AlGaN SCHOTTKY CONTACTS
    summary: For my capstone, I used a genetic algorithm to try about 10,000 designs. In simulation, the tunneling width nearly halved, but reverse leakage went up.
  - url: /projects/6_datapath/
    title: 8-BIT CMOS DATAPATH
    summary: I designed the SRAM and domino decoder and routed the datapath in Cadence Virtuoso. Our design won the Outstanding Project Award.
  - url: /projects/7_resistor/
    title: DIFFUSED SILICON RESISTOR
    summary: I calculated 226 Ω. Sentaurus predicted 167 Ω. The resistor we made in the cleanroom measured just 83 Ω. Here’s what I think happened.
  - url: /projects/5_patch/
    title: 3 GHz PATCH ANTENNA
    summary: We rotated our antenna in 5° steps in the anechoic chamber. The co-polarized patterns matched our HFSS simulation, but the cross-polarized ones didn’t.
  - url: /projects/3_lpf/
    title: 1.1 GHz LOW-PASS FILTER
    summary: We built a fifth-order Chebyshev filter using alternating wide and narrow traces. It met our specs with just 0.356 dB of passband ripple.
  - url: /projects/4_siw/
    title: SIW AND POWER DIVIDER
    summary: Our waveguide measurements agreed with HFSS to within 0.5 dB. We had to double the via spacing on the divider to get it fabricated at MSU. In simulation, that cost us about 400 MHz of bandwidth.
  - url: /projects/2_pa/
    title: RF POWER AMPLIFIER
    summary: We designed our first amplifier for 0.8 to 1.2 GHz and measured 14 dB of gain at 0.5 GHz. Our EM simulation actually predicted the shift. We’d left out the electrical length of the traces between the pads in our circuit model.
---

<style>
  /* Every card: same title size, titles wrapped evenly, and one picture area of the same height.
     Pictures are shown whole (never cropped) on the colour of their own background; the photo fills its area. */
  .projects .card-title { font-size: 1.4rem; line-height: 1.25; letter-spacing: 0.02em; text-wrap: balance; }
  .projects .card-img-top { width: 100%; height: 230px; object-fit: contain; background: #fff; }
  .projects .card-img-top[src*="pa_board"] { object-fit: cover; }
  .projects .card-img-top[src*="lpf_layout"] { background: #000; }
  .projects .card-img-top[src*="fncad-hemt"] { background: #0c1020; }
  .projects .card-img-top[src*="fr408hr-first-board"] { background: #000; }
  @media (max-width: 767px) {
    .projects .card-img-top[src*="fncad-hemt"],
    .projects .card-img-top[src*="fr408hr-first-board"] { height: auto; aspect-ratio: 435 / 230; }
  }
  .projects .col > a { display: block; height: 100%; }
  .projects .col > a:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 3px; }
  #back-to-top { bottom: 3.25rem !important; }
  @media (max-width: 575px) {
    #back-to-top { bottom: 3.875rem !important; right: 0.375rem !important; width: 2.25rem !important; height: 2.25rem !important; }
    #back-to-top svg { margin: calc(1.125rem - 12px) auto 0 !important; }
  }
</style>

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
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
  <div class="row row-cols-1 row-cols-md-2">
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
  <div class="row row-cols-1 row-cols-md-2">
    {% assign listed_urls = page.cards | map: "url" %}
    {% for card in page.cards %}
      {% assign item = site.projects | where: "url", card.url | first %}
      {% if item %}
      <div class="col">
        <a href="{{ item.url | relative_url }}" aria-labelledby="project-{{ forloop.index }}" aria-describedby="summary-{{ forloop.index }}">
          <div class="card h-100 hoverable">
            {% include figure.liquid path=item.img class="card-img-top" alt="" sizes="(min-width: 930px) 435px, (min-width: 768px) 46vw, 94vw" %}
            <div class="card-body">
              <h2 id="project-{{ forloop.index }}" class="card-title">{{ card.title | escape }}</h2>
              <p id="summary-{{ forloop.index }}" class="card-text">{{ card.summary | escape }}</p>
              <div class="row ml-1 mr-1 p-0"></div>
            </div>
          </div>
        </a>
      </div>
      {% endif %}
    {% endfor %}
    {% comment %}New projects appear automatically until they have custom card text.{% endcomment %}
    {% for project in sorted_projects %}
      {% unless listed_urls contains project.url %}
        {% include projects.liquid %}
      {% endunless %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
