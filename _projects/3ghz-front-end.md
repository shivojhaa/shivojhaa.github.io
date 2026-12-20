---
layout: page
title: 3.0 GHz FRONT-END BOARD
permalink: /projects/3ghz-front-end/
img: assets/img/rf-front-end/fr408hr-first-board.png
importance: 2
category: research
---

<div id="rf-front">
<style>
  #rf-front { margin-bottom: 3rem; }
  #rf-front [hidden] { display: none !important; }
  #rf-front .rf-views { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); border-bottom: 1px solid var(--global-divider-color); margin: 1.2rem 0 1rem; }
  #rf-front button { font: inherit; font-weight: 400; font-size: .95rem; color: inherit; cursor: pointer; background: none; border: 0; border-bottom: 2px solid transparent; margin-bottom: -1px; padding: .5rem .25rem; min-height: 44px; }
  #rf-front button:hover, #rf-front button[aria-pressed="true"] { color: var(--global-theme-color); }
  #rf-front button[aria-pressed="true"] { border-color: currentColor; font-weight: 500; }
  #rf-front :focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 3px; }
  #rf-front figure { margin: 0 0 1.5rem; }
  #rf-front .rf-layout { display: grid; grid-template-columns: minmax(0,1.55fr) minmax(0,1fr); align-items: center; gap: 1.75rem; }
  #rf-front .rf-image { background: #000; border-radius: .45rem; }
  #rf-front img { display: block; width: 100%; height: auto; margin: auto; border-radius: .45rem; }
  #rf-original img { max-width: 793px; }
  #rf-input img { max-width: 360px; }
  #rf-input .rf-image { background: transparent; }
  #rf-front figcaption { text-align: left; color: inherit; font-size: 1rem; line-height: 1.5; }
  #rf-front figcaption strong { display: block; font-size: 1.08rem; margin-bottom: .35rem; font-weight: 500; }
  #rf-original figcaption { margin-top: .7rem; }
  #rf-gain dl { margin: .5rem 0 1.2rem; }
  #rf-gain dl div { display: flex; justify-content: space-between; padding: .45rem 0; border-bottom: 1px solid var(--global-divider-color); font-variant-numeric: tabular-nums; }
  #rf-gain dt { font-weight: 400; }
  #rf-gain dd { margin: 0; font-weight: 500; }
  body > .medium-zoom-overlay { z-index: 1040; }
  body > .medium-zoom-image--opened { z-index: 1041; }
  @media (max-width: 700px) {
    #rf-front .rf-views { grid-template-columns: repeat(2,minmax(0,1fr)); gap: .25rem .5rem; }
    #rf-front .rf-layout { grid-template-columns: minmax(0,1fr); gap: 1rem; }
  }
</style>
<p>I’m designing a 3.0 GHz front-end board for <a href="https://sites.google.com/msu.edu/unmannedsystems/home?pli=1&amp;authuser=0" target="_blank" rel="noopener noreferrer">MSU Unmanned Systems</a>. Our goal is to detect targets with a low radar cross section (RCS) at 300 m. I’m using a Mini-Circuits SAV-541 in the preamp to drive an NXP AFT-series LDMOS transistor in the class AB power amplifier. I built the first iteration of the preamp on FR408HR. I designed it for 3.0 GHz, but it operated from 1.2 to 1.8 GHz. Given how far the frequency shifted, I redesigned the input match with a higher Q to give myself more room to tune the center frequency. The current preamp is unconditionally stable from 10 MHz to 5 GHz.</p>
<p>I’m currently designing the LDMOS power amplifier using load-pull. I’m looking at how the output power and efficiency vary with the load impedance at 3.0 GHz. Once I choose a load impedance, I’ll use it to design the output matching network. For the interstage match, I need to account for the input impedance of the LDMOS transistor and how much power the SAV-541 can deliver before it starts to compress.</p>
<div class="rf-views" role="group" aria-label="Preamp design and results" hidden>
  <button type="button" aria-pressed="true" aria-controls="rf-original">First board</button>
  <button type="button" aria-pressed="false" aria-controls="rf-gain">Gain (S<sub>21</sub>)</button>
  <button type="button" aria-pressed="false" aria-controls="rf-output">Output match</button>
  <button type="button" aria-pressed="false" aria-controls="rf-input">Input match</button>
</div>
<div aria-live="polite">
  <figure id="rf-original">
    <div class="rf-image"><img data-zoomable src="/assets/img/rf-front-end/fr408hr-first-board.png" width="793" height="343" alt="First FR408HR preamp layout with the simulation mesh over the board traces and component pads."></div>
    <figcaption>First iteration of the FR408HR board with the electromagnetic simulation mesh.</figcaption>
  </figure>
  <figure id="rf-gain" class="rf-layout">
    <img data-zoomable src="/assets/img/rf-front-end/preamp-s21.png" width="711" height="656" loading="lazy" alt="Momentum Microwave EM simulation of preamp S21 from 0 to 4 GHz with two markers on either side of 3 GHz.">
    <figcaption>
      <strong>Preamp gain (S<sub>21</sub>)</strong>
      In the Momentum Microwave EM simulation, I checked S<sub>21</sub> at 200 MHz on either side of 3.0 GHz.
      <dl>
        <div><dt>2.8 GHz</dt><dd>11.481 dB</dd></div>
        <div><dt>3.2 GHz</dt><dd>11.349 dB</dd></div>
      </dl>
      The gain differs by 0.132 dB between the two markers.
    </figcaption>
  </figure>
  <figure id="rf-output" class="rf-layout">
    <div class="rf-image"><img data-zoomable src="/assets/img/rf-front-end/preamp-output-match.png" width="643" height="287" loading="lazy" alt="Preamp output matching network with a folded transmission line between two tapered sections."></div>
    <figcaption><strong>Preamp output match</strong>I folded the transmission line between the two tapered sections of the output network.</figcaption>
  </figure>
  <figure id="rf-input" class="rf-layout">
    <div class="rf-image"><img data-zoomable src="/assets/img/rf-front-end/preamp-input-match.png" width="501" height="645" loading="lazy" alt="Preamp input matching network with the horizontal feed, pads and via arrays above and below it."></div>
    <figcaption><strong>Preamp input match</strong>With the first board operating well below 3.0 GHz, I wanted to be able to tune the input match over a larger frequency range.</figcaption>
  </figure>
</div>
<p><a href="/projects/">← All projects</a></p>
<script>
(function () {
  const root = document.getElementById("rf-front");
  const group = root.querySelector(".rf-views");
  const buttons = group.querySelectorAll("button");
  function show(selected) {
    buttons.forEach(function (button) {
      const active = button === selected;
      button.setAttribute("aria-pressed", String(active));
      document.getElementById(button.getAttribute("aria-controls")).hidden = !active;
    });
  }
  buttons.forEach(function (button) {
    button.addEventListener("click", function () { show(button); });
  });
  show(buttons[0]);
  group.hidden = false;
  document.addEventListener("DOMContentLoaded", function () {
    if (typeof mediumZoom !== "function") return;
    root.querySelectorAll("img[data-zoomable]").forEach(function (image) {
      image.tabIndex = 0;
      image.setAttribute("role", "button");
      image.setAttribute("aria-label", "Enlarge image. " + image.alt);
      image.addEventListener("keydown", function (event) {
        if (event.key === "Enter" || event.key === " ") {
          event.preventDefault();
          image.click();
        }
      });
    });
  });
})();
</script>
</div>
