---
layout: page
title: FNCAD2D
img: assets/img/projects/fncad_iv.png
importance: 1
category: research
---

<div class="fv" id="fv">
<style>
.fv{--fv-line:var(--global-divider-color,#d0d7de);--fv-card:var(--global-card-bg-color,#fff);--fv-ac:var(--global-theme-color,#2a7ae2);margin:1.5rem 0 3rem}
.fv *{box-sizing:border-box}
.fv-wip{margin:0 0 18px;padding:14px 18px;border:1px dashed var(--fv-line);border-left:3px solid var(--fv-ac);border-radius:12px;font-size:.92rem;line-height:1.5}
.fv-wip b{display:block;margin-bottom:.2rem;text-transform:uppercase;letter-spacing:.04em;font-size:.8rem}
.fv-wip ol{margin:.4rem 0 0 1.2rem;padding:0}
.fv-tiles{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.fv-tile{display:flex;flex-direction:column;gap:.4rem;align-items:flex-start;text-align:left;padding:22px 22px 20px;border:1px solid var(--fv-line);border-radius:16px;background:var(--fv-card);color:inherit;cursor:pointer;font:inherit;transition:transform .18s ease,border-color .18s ease,box-shadow .18s ease}
.fv-tile:hover,.fv-tile:focus-visible{transform:translateY(-2px);border-color:var(--fv-ac);box-shadow:0 8px 24px rgba(0,0,0,.12);outline:none}
.fv-tile[aria-expanded="true"]{border-color:var(--fv-ac);box-shadow:0 0 0 1px var(--fv-ac) inset}
.fv-tile svg{width:34px;height:34px;stroke:var(--fv-ac);fill:none;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round}
.fv-tile b{font-size:1.15rem;letter-spacing:.02em;text-transform:uppercase}
.fv-tile span{font-size:.88rem;opacity:.7}
.fv-panel{margin-top:18px;padding:20px;border:1px solid var(--fv-line);border-top:3px solid var(--fv-ac);border-radius:16px;background:var(--fv-card)}
.fv-panel[hidden]{display:none}
.fv-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
.fv-fig{margin:0;display:flex;flex-direction:column;gap:8px}
.fv-fig .fv-img{background:#fff;border:1px solid var(--fv-line);border-radius:12px;padding:8px;display:flex;align-items:center;justify-content:center;flex:1}
.fv-fig img{display:block;width:100%;height:auto;border-radius:6px}
.fv-fig figcaption{font-size:.86rem;line-height:1.4}
.fv-fig figcaption b{display:block;font-size:.92rem}
.fv-wide{grid-column:1/-1}
@media(max-width:700px){.fv-tiles,.fv-grid{grid-template-columns:1fr}}
</style>

<div class="fv-wip">
<b>Work in progress</b>
This page is still being built. FnCAD is validating more devices, and each one will be added here as it is finished. Next:
<ol>
<li>An AlGaN/GaN HEMT, comparing Monte Carlo with FnCAD</li>
<li>EPFL power diodes</li>
<li>UW-Madison diodes</li>
<li>AlGaN-channel HEMTs</li>
</ol>
</div>

<div class="fv-tiles">
<button class="fv-tile" type="button" aria-expanded="false" aria-controls="fv-si" data-target="fv-si">
<svg viewBox="0 0 24 24"><path d="M3 17h5l3-10 3 14 3-8h4"/></svg>
<b>Silicon verification</b>
<span>PN diode, Schottky diode Smith chart, 180 nm MOSFET</span>
</button>
<button class="fv-tile" type="button" aria-expanded="false" aria-controls="fv-gan" data-target="fv-gan">
<svg viewBox="0 0 24 24"><path d="M12 3l8 4.5v9L12 21l-8-4.5v-9z"/><path d="M12 12l8-4.5M12 12v9M12 12L4 7.5"/></svg>
<b>GaN HEMT verification</b>
<span>Electron temperature and I–V curves against Tunga et al.</span>
</button>
</div>

<section class="fv-panel" id="fv-si" hidden>
<div class="fv-grid">
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_pn_equilibrium.png" alt="PN diode band diagram at equilibrium" loading="lazy"></div><figcaption><b>PN diode, equilibrium</b>Conduction band, valence band and the flat Fermi level across the junction.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_pn_forward.png" alt="PN diode band diagram under forward bias" loading="lazy"></div><figcaption><b>PN diode, forward bias</b>Bands with the electron and hole quasi-Fermi levels, F<sub>n</sub> and F<sub>p</sub>.</figcaption></figure>
<figure class="fv-fig fv-wide"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_cg_frequency.webp" alt="Small-signal conductance and capacitance against frequency" loading="lazy"></div><figcaption><b>Small-signal G and C versus frequency</b>Conductance and capacitance from 1 kHz to 10 GHz at 0.30 V.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_smith_s11.png" alt="S11 on a Smith chart" loading="lazy"></div><figcaption><b>Si Schottky diode, S11 on the Smith chart</b>Reflection coefficient of a basic silicon Schottky diode, swept in frequency.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_mosfet_idvd.png" alt="Silicon MOSFET output characteristics against Sentaurus" loading="lazy"></div><figcaption><b>180 nm Si MOSFET, I<sub>D</sub>–V<sub>D</sub></b>Output curves at V<sub>G</sub> = 0.3, 0.6, 0.9 and 1.2 V. Lines are FnCAD2D, circles are Sentaurus.</figcaption></figure>
<figure class="fv-fig fv-wide"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si_mosfet_mesh.webp" alt="Delaunay mesh and Voronoi cells of the MOSFET" loading="lazy"></div><figcaption><b>180 nm Si MOSFET, mesh</b>Delaunay triangles with their Voronoi control volumes: 8180 nodes, 15942 triangles.</figcaption></figure>
</div>
</section>

<section class="fv-panel" id="fv-gan" hidden>
<div class="fv-grid">
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/gan_te_10V.png" alt="Electron temperature along the channel at VDS = 10 V" loading="lazy"></div><figcaption><b>Electron temperature, V<sub>DS</sub> = 10 V</b>FnCAD2D FKT against the FKT code and Sentaurus of Tunga et al.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/gan_te_50V.png" alt="Electron temperature along the channel at VDS = 50 V" loading="lazy"></div><figcaption><b>Electron temperature, V<sub>DS</sub> = 50 V</b>FnCAD2D FKT against the FKT code of Tunga et al.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/gan_iv_fkt.png" alt="GaN HEMT I-V curves with Fermi kinetics transport" loading="lazy"></div><figcaption><b>I<sub>D</sub>–V<sub>DS</sub>, Fermi kinetics transport</b>V<sub>GS</sub> = 0 to −4 V. Lines are FnCAD2D, circles are the FKT code and crosses are Sentaurus.</figcaption></figure>
<figure class="fv-fig"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/gan_iv_fkt_log.png" alt="GaN HEMT I-V curves with Fermi kinetics transport, log scale" loading="lazy"></div><figcaption><b>I<sub>D</sub>–V<sub>DS</sub>, Fermi kinetics, log scale</b>The same curves on a log axis, which shows the near-threshold region.</figcaption></figure>
<figure class="fv-fig fv-wide"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/gan_iv_dd.png" alt="GaN HEMT I-V curves with drift-diffusion" loading="lazy" style="max-width:640px"></div><figcaption><b>I<sub>D</sub>–V<sub>DS</sub>, drift-diffusion</b>V<sub>GS</sub> = 0 to −4 V. Lines are FnCAD2D, circles are the drift-diffusion code of Tunga et al. and crosses are Sentaurus.</figcaption></figure>
</div>
</section>

<script>
(function () {
  var root = document.getElementById("fv");
  var tiles = root.querySelectorAll(".fv-tile");
  function show(id) {
    tiles.forEach(function (t) {
      var on = t.getAttribute("data-target") === id && t.getAttribute("aria-expanded") !== "true";
      t.setAttribute("aria-expanded", on ? "true" : "false");
      document.getElementById(t.getAttribute("data-target")).hidden = !on;
    });
  }
  tiles.forEach(function (t) {
    t.addEventListener("click", function () { show(t.getAttribute("data-target")); });
  });
})();
</script>
</div>
