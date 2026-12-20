---
layout: about
title: about
permalink: /
subtitle: Radio Frequency Devices and Semiconductors
description: Shivanshu Ojha’s personal projects in RF electronics, semiconductor devices and circuit design.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # set to true once _bibliography/papers.bib has entries marked selected={true}
social: false # The contact links appear under the bio.

announcements:
  enabled: false # Turn this back on when there is news to share.
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<style>
  .container[role="main"] { position: relative; z-index: 1; }
  .post-header h1.post-title { font-weight: 700; }
  html, body { overflow-x: clip; }
  .hero-mountains {
    position: absolute;
    z-index: -1;
    top: -3rem;
    left: 50%;
    width: 100vw;
    height: 620px;
    transform: translateX(-50%);
    background: url("{{ '/assets/img/banner.jpg' | relative_url }}") center 35% / cover no-repeat;
    opacity: 0.5;
    -webkit-mask-image: linear-gradient(to bottom, #000 0%, rgba(0, 0, 0, 0.75) 45%, transparent 100%);
    mask-image: linear-gradient(to bottom, #000 0%, rgba(0, 0, 0, 0.75) 45%, transparent 100%);
    pointer-events: none;
  }
  html[data-theme="dark"] .hero-mountains { opacity: 0.35; }
  .home-contact { display: flow-root; width: calc(70% - 1rem); margin: 1.25rem 0; }
  .home-contact .contact-icons { display: flex; align-items: center; justify-content: flex-start; gap: 1.25rem; font-size: 2.25rem; line-height: 1; }
  .home-contact .contact-icons a { display: inline-flex; align-items: center; justify-content: center; min-height: 44px; }
  .home-contact .contact-icons a:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 4px; }
  .home-contact .contact-note { margin-top: .8rem; text-align: left; }
  .home-projects { clear: both; }
  .home-projects .home-heading { display: flex; flex-wrap: wrap; gap: .4rem 1rem; align-items: baseline; justify-content: space-between; margin-bottom: .9rem; }
  .home-projects h2 { margin: 0; }
  .home-heading a { font-size: .95rem; white-space: nowrap; }
  .home-highlights { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 1.25rem; }
  .home-highlights a { display: grid; align-content: start; gap: .6rem; line-height: 1.35; color: inherit; font-weight: 400; text-wrap: balance; }
  .home-highlights img { width: 100%; aspect-ratio: 435/230; object-fit: contain; border-radius: .4rem; background: #fff; }
  .home-highlights .home-fncad { background: #0c1020; }
  .home-highlights .home-rf { background: #000; }
  .home-highlights .text-nowrap { display: inline-block; white-space: nowrap; }
  .home-highlights a:hover, .home-highlights a:focus-visible { color: var(--global-theme-color); text-decoration: none; }
  .home-highlights a:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 4px; }
  @media (max-width: 640px) {
    .home-projects h2 { font-size: 1.5rem; }
    .home-highlights { grid-template-columns: 1fr; gap: .9rem; }
    .home-highlights a { grid-template-columns: minmax(0, 38%) 1fr; align-items: center; gap: 1rem; }
  }
  .home-quote { margin: 1.75rem 0 1.5rem; border-left: 2px solid var(--global-theme-color); padding: .15rem 0 .15rem 1rem; }
  .home-quote p { margin: 0 0 .5rem; }
  .home-quote figcaption { font-size: .94rem; }
  @media (max-width: 575px) {
    .home-contact { width: 100%; margin: 1.25rem auto 1.75rem; }
    .home-contact .contact-icons { font-size: 2rem; }
    #back-to-top {
      bottom: 3.875rem !important;
      right: 0.375rem !important;
      width: 2.25rem !important;
      height: 2.25rem !important;
    }
    #back-to-top svg { margin: calc(1.125rem - 12px) auto 0 !important; }
  }
</style>
<div class="hero-mountains" aria-hidden="true"></div>

I started writing FnCAD as a 1D drift-diffusion solver during my undergraduate research at MSU. I wanted to simulate GaN HEMTs, so I ended up writing the 2D version from scratch in Python. I also enjoy building RF circuits out of discrete components. I’m currently working on a 3 GHz radar front end for MSU Unmanned Systems. I’m from India, spent much of my life in Tbilisi, Georgia, and have studied and worked in the U.S.

<div class="social home-contact">
  <div class="contact-icons">
    <a href="mailto:{{ site.data.socials.email }}" aria-label="Email" title="Email"><i class="fa-solid fa-envelope" aria-hidden="true"></i></a>
    <a href="https://github.com/{{ site.data.socials.github_username }}" aria-label="GitHub" title="GitHub" rel="external nofollow noopener" target="_blank"><i class="fa-brands fa-github" aria-hidden="true"></i></a>
    <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" aria-label="LinkedIn" title="LinkedIn" rel="external nofollow noopener" target="_blank"><i class="fa-brands fa-linkedin" aria-hidden="true"></i></a>
  </div>
  <div class="contact-note">Email is the best way to reach me.</div>
</div>

<div class="home-projects">
  <div class="home-heading">
    <h2>project highlights</h2>
    <a href="{{ '/projects/' | relative_url }}">all projects <span aria-hidden="true">→</span></a>
  </div>
  <div class="home-highlights">
    <a href="{{ '/projects/fncad/' | relative_url }}">
      <img class="home-fncad" src="{{ '/assets/img/projects/fncad-hemt.png' | relative_url }}" alt="">
      <span>FnCAD: Validation Plots</span>
    </a>
    <a href="{{ '/projects/3ghz-front-end/' | relative_url }}">
      <img class="home-rf" src="{{ '/assets/img/rf-front-end/fr408hr-first-board.png' | relative_url }}" alt="">
      <span>RF Amplifiers for <span class="text-nowrap">low-RCS</span> Drone Sensing</span>
    </a>
    <a href="{{ '/projects/6_datapath/' | relative_url }}">
      <img src="{{ '/assets/img/projects/datapath_layout.png' | relative_url }}" alt="">
      <span>8-bit CMOS Datapath</span>
    </a>
  </div>
</div>

<figure class="home-quote">
  <p>At Bayer, I helped build an imaging setup for the injector team. After I left, my colleague Dr. Benjamin S. Goldschmidt wrote to tell me they were still using and improving it.</p>
  <p><em>“Thank you again for all the great work you did. It really did help and is allowing us to have a very powerful tool to understand many things … with our injectors.”</em></p>
  <figcaption>— Dr. Benjamin S. Goldschmidt, Staff Engineer, Bayer · Pittsburgh, PA</figcaption>
</figure>
