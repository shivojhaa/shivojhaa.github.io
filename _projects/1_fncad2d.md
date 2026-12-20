---
layout: page
title: FnCAD
permalink: /projects/fncad/
description: Fermi Electron CAD · A 2D semiconductor device simulator I developed independently in Python.
img: assets/img/projects/fncad-hemt.png
importance: 1
category: research
---

<div class="fv" id="fv">
<style>
.fv{--fv-line:var(--global-divider-color,#d0d7de);--fv-card:var(--global-card-bg-color,#fff);--fv-ac:var(--global-theme-color,#2a7ae2);margin:1.25rem 0 3rem}
.fv *{box-sizing:border-box}
.fv [hidden]{display:none!important}
.fv h2{font-size:1.55rem;line-height:1.25;margin:1.5rem 0 .75rem;text-wrap:balance}
.fv p{line-height:1.55;margin:0 0 .85rem}
.fv-credit{margin:0 0 1.35rem;padding-left:1rem;border-left:2px solid var(--fv-ac);font-size:.95rem}
.fv-credit strong{font-weight:500}
.fv-credit p{margin:0}
.fv-demo{
  margin:1.45rem 0 1.65rem;padding:clamp(1rem,3vw,1.65rem);
  background:var(--global-bg-color,#fff);border:1px solid var(--global-text-color,#000);
  border-radius:.35rem;scroll-margin-top:5rem
}
.fv .fv-demo h2{margin:0 0 1rem}
.fc-triggers{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.65rem;margin:0 0 1.35rem}
.fc-triggers button,.fc-window button{display:inline-flex;justify-content:center;align-items:center;gap:.5rem;min-height:42px;margin:0;border:none;background:transparent;color:inherit;cursor:pointer;font:inherit;font-size:.92rem;line-height:1.3}
.fc-triggers button{border:1px solid var(--fv-line);border-radius:.55rem;background:var(--fv-card);padding:.55rem .85rem;font-weight:400}
.fc-triggers svg,.fc-window svg{width:1.1rem;height:1.1rem;fill:none;stroke:currentColor;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round;flex:none}
.fc-triggers svg,.fc-triggers button:hover,.fc-window button:hover{color:var(--fv-ac)}
.fc-triggers button:hover{border-color:var(--fv-ac)}
.fc-triggers button:focus-visible,.fc-window :is(button,pre):focus-visible{outline:2px solid var(--fv-ac);outline-offset:2px}
html:has(.fc-window[open],.fv-tem[open]){overflow:hidden}
.fc-window{
  position:fixed;inset:0;width:min(41rem,calc(100% - 1.6rem));max-width:none;
  max-height:85vh;max-height:min(86dvh,45rem);height:fit-content;overflow:hidden;
  padding:0;margin:auto;border:1px solid var(--fv-line);border-radius:1rem;
  background:var(--global-bg-color,#fff);color:var(--global-text-color,#222);font:inherit;
  box-shadow:0 16px 52px rgba(0,0,0,.2)
}
.fc-window:not([open]){display:none}
.fc-window[open]{display:grid;grid-template-rows:auto auto minmax(0,1fr) auto}
.fc-window::backdrop{background:rgba(14,13,21,.45);backdrop-filter:blur(3px)}
.fc-head,.fc-foot{display:flex;align-items:center;justify-content:space-between;gap:.5rem}
.fc-head{padding:.75rem .9rem .1rem 1.3rem}
.fv .fc-head h2{font-size:1.25rem;font-weight:400;margin:0}
.fc-window .fc-close{width:42px;border-radius:50%}
.fc-close svg{width:1.2rem;height:1.2rem}
.fc-close:hover{background:color-mix(in srgb,var(--fv-ac) 7%,transparent)}
.fc-choices{display:flex;gap:1.2rem;border-bottom:1px solid var(--fv-line);padding:0 1.3rem}
.fc-choices button{border-bottom:2px solid transparent;margin-bottom:-1px;padding:.6rem .15rem;font-weight:400}
.fc-choices button[aria-pressed="true"]{border-color:var(--fv-ac);color:var(--fv-ac);font-weight:500}
.fc-body{min-width:0;min-height:0;overflow:auto;overscroll-behavior:contain;padding:1rem 1.3rem .2rem}
.fc-example p{font-size:.96rem;line-height:1.45}
.fv .fc-example pre{
  margin:0;padding:1rem;border-radius:.6rem;white-space:pre;overflow:auto;
  font:normal .87rem/1.55 ui-monospace,Consolas,'Liberation Mono',monospace;
  background:color-mix(in srgb,var(--global-text-color) 5%,var(--global-bg-color));
  border:1px solid var(--fv-line);color:inherit;tab-size:4
}
.fv .fc-example pre code{font:inherit;white-space:inherit;overflow-wrap:normal;word-break:normal;background:none;padding:0;color:inherit}
.fc-s{color:#176651}
.fc-n{color:#2755a2}
.fc-k,.fc-f{color:var(--fv-ac);font-weight:600}
html[data-theme="dark"] .fc-s{color:#98d99b}
html[data-theme="dark"] .fc-n{color:#eabc88}
.fc-foot{padding:.25rem 1.2rem .5rem 1.3rem}
.fc-foot small{font-size:.81rem;opacity:.8;line-height:1.4;overflow-wrap:anywhere}
.fc-window .fc-copy{color:var(--fv-ac);font-size:.9rem;font-weight:500;flex-shrink:0;padding:.25rem}
@media(max-width:760px){
  .fc-triggers{grid-template-columns:1fr;gap:.45rem;margin-bottom:1rem}
  .fc-triggers button{justify-content:flex-start;min-height:44px;gap:.65rem}
  .fc-choices{padding:0 .9rem;gap:.3rem;justify-content:space-between}
  .fc-choices button{font-size:.9rem}
  .fc-head{padding:.45rem .5rem 0 .95rem}
  .fc-body{padding:.8rem .9rem .15rem}
  .fc-foot{padding:.2rem .8rem .4rem .95rem}
  .fv .fc-example pre{font-size:.8rem;padding:.75rem .55rem}
  .fc-cont::before{content:"\A" attr(data-indent);white-space:pre}
  .fc-foot small{max-width:11rem}
}
@media(max-height:500px){
  .fc-window{max-height:calc(100dvh - .75rem)}
  .fc-head,.fc-foot{padding-block:.1rem}
  .fc-window button{min-height:34px;padding-block:.2rem}
}
.fv-mesh{display:grid;grid-template-columns:minmax(0,1.18fr) minmax(0,1fr);align-items:center;gap:clamp(1.25rem,3.2vw,2.35rem);margin:0}
.fv .fv-mesh figcaption{text-align:left;color:inherit;font-size:1rem;line-height:1.55}
.fv-mesh figcaption strong{display:block;font-size:1.09rem;font-weight:500;margin-bottom:.45rem;line-height:1.32}
.fv-mesh figcaption p:last-child{margin-bottom:0}
.fv-scales{display:flex;justify-content:space-between;border-bottom:1px solid var(--fv-line);margin-bottom:.85rem}
.fv-scales button{font:inherit;font-size:.94rem;font-weight:400;line-height:1.35;min-height:44px;flex:1;cursor:pointer;background:none;color:inherit;padding:.55rem .15rem;border:0;border-bottom:2px solid transparent;margin-bottom:-1px}
.fv-scales button[aria-pressed="true"]{border-color:var(--fv-ac);color:var(--fv-ac);font-weight:500}
.fv-scales button:hover{color:var(--fv-ac)}
.fv .fv-scales button:focus-visible,.fv .fv-times button:focus-visible{outline:2px solid var(--fv-ac);outline-offset:3px}
.fv-times{display:flex;align-items:center;flex-wrap:wrap;gap:.45rem;margin-bottom:.85rem;font-size:.94rem}
.fv-times span{margin-right:.3rem}
.fv-times button{font:inherit;color:inherit;border:1px solid var(--fv-line);border-radius:.45rem;min-height:2.5rem;background:var(--fv-card);padding:.35rem .85rem;cursor:pointer}
.fv-times button:hover,.fv-times button[aria-pressed="true"]{border-color:var(--fv-ac);color:var(--fv-ac)}
.fv-times button[aria-pressed="true"]{font-weight:500;background:color-mix(in srgb,var(--fv-ac) 5%,var(--fv-card))}
/* Each window frames one scale of the 2100 × 1350 mesh export. */
.fv-mesh-window{--x:217;--cy:325;--w:1744;position:relative;overflow:hidden;aspect-ratio:1744/502;background:white;border-radius:.35rem}
.fv-mesh[data-scale="channel"] .fv-mesh-window{--x:132;--cy:849;--w:883}
.fv-mesh[data-scale="edge"] .fv-mesh-window{--x:1163;--cy:846;--w:883}
.fv .fv-mesh-window img{position:absolute;display:block;width:calc(100% * 2100 / var(--w));max-width:none;height:auto;left:calc(-100% * var(--x) / var(--w));top:50%;transform:translateY(calc(-100% * var(--cy) / 1350))}
.fv-dimension{display:flex;align-items:center;gap:.75rem;margin-top:.55rem;font-size:.83rem;font-variant-numeric:tabular-nums;opacity:.8}
.fv-dimension::before,.fv-dimension::after{content:"";flex:1;height:.55rem;background:linear-gradient(currentColor,currentColor) center/100% 1px no-repeat;opacity:.58}
.fv-dimension::before{border-left:1px solid}
.fv-dimension::after{border-right:1px solid}
@media(max-width:750px){
  .fv-mesh{grid-template-columns:minmax(0,1fr);gap:1rem}
  .fv-scales button{font-size:.9rem}
  #fv-tunga .fv-scales{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:.25rem .5rem}
  #fv-tunga .fv-scales button{margin:0;text-wrap:balance}
}
.fv-device{display:grid;grid-template-columns:minmax(0,1.23fr) minmax(0,1fr);align-items:center;gap:1.7rem;margin:1.25rem 0 1.55rem}
.fv-device figcaption{font-size:1rem;line-height:1.5;color:inherit;text-align:left}
.fv-device figcaption>strong{display:block;font-size:1.07rem;font-weight:500;margin:0 0 .28rem}
.fv-device figcaption p:last-child{margin-bottom:0}
.fv-device.fv-device-wide{grid-template-columns:minmax(0,1.4fr) minmax(0,1fr)}
.fv-device.fv-chen{grid-template-columns:minmax(0,.54fr) minmax(0,1fr)}
.fv-device.fv-chen>img{max-width:19rem;justify-self:center}
.fv-device>img{display:block;width:100%;height:auto;padding:.5rem;border:1px solid var(--fv-line);border-radius:.6rem;background:white}
.fv-device .fv-source{font-size:.93rem}
.fv-device .fv-source svg{width:.92em;height:.92em;vertical-align:-.04em;fill:none;stroke:currentColor;stroke-width:1.8}
.fv-eisen-links{display:flex;align-items:center;gap:.4rem 1.1rem;flex-wrap:wrap}
.fv-eisen-links button{color:var(--fv-ac);font:inherit;font-size:.93rem;line-height:1.5;border:0;background:none;padding:.25rem 0;cursor:pointer}
.fv-eisen-links button:hover{text-decoration:underline}
.fv-eisen-links button:focus-visible{outline:2px solid var(--fv-ac);outline-offset:3px}
.fv-tem{width:min(28rem,calc(100% - 2rem));max-height:92dvh;overflow:auto;padding:0 1rem 1rem;margin:auto;background:var(--global-bg-color,#fff);color:inherit;border:1px solid var(--fv-line);border-radius:.8rem}
.fv-tem::backdrop{background:rgba(14,13,21,.48)}
.fv-tem form{display:flex;justify-content:space-between;align-items:center;font-size:1.07rem;font-weight:500;gap:.5rem;padding:.3rem 0}
.fv-tem button{background:none;color:inherit;cursor:pointer;border:0;font-size:1.55rem;line-height:1;width:42px;height:42px}
.fv-tem img{display:block;width:auto;max-width:100%;max-height:calc(90dvh - 11rem);height:auto;margin:0 auto}
.fv-tem figure{margin:0}
.fv-tem figcaption{margin-top:.7rem;font-size:.93rem;color:inherit;text-align:left;line-height:1.5}
.fv .fv-dc figcaption{font-size:1rem;line-height:1.5;color:inherit;text-align:left;margin-bottom:.4rem}
.fv .fv-dc figcaption b{font-size:1.07rem;font-weight:500;margin:.15rem 0 .28rem}
.fv .fv-dc .text-nowrap{white-space:nowrap}
#fv-drdo-transfer,#fv-epfl-transfer{margin:1.75rem auto 0;scroll-margin-top:5rem}
#fv-epfl-transfer .fv-img img{max-width:clamp(30rem,calc(134svh - 21rem),50rem)}
#fv-eisenbeiser .fv-img img{max-width:clamp(32rem,calc(164svh - 31rem),50rem)}
@media(min-width:760px) and (max-height:820px){
  #fv-drdo-transfer{max-width:clamp(35rem,calc(161svh - 24rem),100%)}
}
.fv-device.fv-heat{grid-template-columns:minmax(0,1.8fr) minmax(0,1fr);gap:1.35rem;margin:1.1rem 0 1.65rem}
.fv-heat img,#fv-mos .fv-device>img{padding:0}
.fv .fv-panel .fv-device{margin:.25rem 0 1.35rem}
@media(max-width:700px){
  .fv .fv-device,.fv .fv-device.fv-heat{grid-template-columns:1fr;gap:.8rem}
  .fv-device figcaption>strong{font-size:1.02rem}
}
.fv img:focus-visible{outline:2px solid var(--fv-ac);outline-offset:3px}
.fv-example{display:grid;grid-template-columns:minmax(0,1.8fr) minmax(0,1fr);gap:1.35rem;align-items:center;margin:0 0 1rem}
.fv-example img{display:block;width:100%;height:auto;background:#fff;border:1px solid var(--fv-line);border-radius:12px}
.fv-example figcaption{color:inherit;font-size:1rem;line-height:1.5;text-align:left}
.fv-example figcaption p:last-child{margin:0}
.fv .fv-note{font-size:.92rem;line-height:1.5}
.fv-math{display:inline-flex;align-items:center;gap:.6rem;cursor:pointer;background:var(--fv-card);color:var(--fv-ac);font:inherit;font-weight:500;font-size:.94rem;line-height:1.4;padding:.72rem 1rem;min-height:44px;margin:.15rem 0 .25rem;border:1px solid var(--fv-line);border-radius:12px;scroll-margin-top:6rem}
.fv-math:hover{border-color:var(--fv-ac)}
.fv-math svg,.fm-window svg{width:1.1rem;height:1.1rem;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;flex:none}
.fv-math:focus-visible,.fm-window :is(button,summary,select,a,[tabindex]):focus-visible{outline:2px solid var(--fv-ac);outline-offset:3px}
html:has(.fm-window[open]){overflow:hidden}
.fm-window{
  --fm-tint:color-mix(in srgb,var(--fv-ac) 8%,transparent);
  --fm-muted:color-mix(in srgb,var(--global-text-color) 70%,var(--global-bg-color));
  position:fixed;inset:0;margin:auto;padding:0;border:1px solid var(--fv-line);border-radius:18px;
  width:min(57rem,calc(100% - 2.5rem));height:min(45.5rem,calc(100% - 3rem));
  max-width:none;max-height:calc(100dvh - 2.5rem);overflow:hidden;
  font:inherit;color:var(--global-text-color);background:var(--global-bg-color);
  box-shadow:0 20px 72px rgba(0,0,0,.22)
}
.fm-window::backdrop{background:rgba(14,13,21,.45);backdrop-filter:blur(3px)}
.fm-window:not([open]){display:none}
.fm-window[open]{display:grid;grid-template-rows:auto minmax(0,1fr) auto}
.fm-window button,.fm-window select{font:inherit;color:inherit;background:none;cursor:pointer;border:0;margin:0}
.fm-head,.fm-foot{display:flex;align-items:center;justify-content:space-between;gap:.4rem;padding:.7rem 1.25rem}
.fm-head{border-bottom:1px solid var(--fv-line)}
.fv .fm-head h2{font-size:1.28rem;font-weight:400;margin:0}
.fm-window .fm-close{display:grid;place-items:center;width:2.5rem;height:2.5rem;flex:none;border-radius:50%}
.fm-close svg{width:1.25rem;height:1.25rem}
.fm-close:hover,.fm-window .fm-back:hover:not(:disabled){background:var(--fm-tint);color:var(--fv-ac)}
.fm-layout{display:grid;grid-template-columns:14.5rem minmax(0,1fr);min-height:0}
.fm-topics{padding:1.05rem .7rem;overflow:auto;border-right:1px solid var(--fv-line);background:color-mix(in srgb,var(--global-text-color) 2.5%,var(--global-bg-color))}
.fm-window .fm-topics button{display:flex;align-items:center;gap:.65rem;text-align:left;width:100%;padding:.78rem .6rem;margin-bottom:.28rem;border-radius:.6rem;font-size:.93rem;line-height:1.35}
.fm-topics span{font-size:.77rem;font-weight:500;font-variant-numeric:tabular-nums;color:var(--fm-muted)}
.fm-topics button:hover,.fm-topics button:hover span{color:var(--fv-ac)}
.fm-topics button[aria-selected="true"]{font-weight:500;color:var(--fv-ac);background:var(--fm-tint)}
.fm-topics button[aria-selected="true"] span{color:inherit}
.fm-window .fm-picker{display:none}
.fm-panel{min-width:0;min-height:0;overflow:auto;overscroll-behavior:contain;padding:1.35rem 1.6rem 1.5rem;font-size:.95rem;scrollbar-width:thin}
.fm-window .fm-panel:focus-visible{outline-offset:-3px}
.fm-panel h3{margin:0 0 .8rem;font-size:1.45rem;line-height:1.25;font-weight:400;text-wrap:balance}
.fm-panel p{margin:0 0 .68rem;line-height:1.52}
.fm-panel > :last-child{margin-bottom:0}
.fm-panel .fv-equation{border-left:2px solid var(--fv-ac);padding:.22rem .15rem .42rem .88rem;margin:.62rem 0;font-size:1rem;overflow-x:auto;overflow-y:hidden}
.fm-panel .fv-equation mjx-container[display="true"]{margin:.27rem 0!important;text-align:left!important}
.fm-panel .fv-equation mjx-container[display="true"] + mjx-container[display="true"]{margin-top:.7rem!important}
.fm-panel .fv-reading{border-top:1px solid var(--fv-line);padding-top:.8rem;margin-top:1rem;font-size:.88rem}
.fm-panel details{margin:.4rem 0}
.fm-panel summary{display:list-item;cursor:pointer;color:var(--fv-ac);font-weight:500;font-size:.92rem;padding:.35rem 0}
.fm-panel summary:hover{text-decoration:underline}
.fm-panel details[open] summary{margin-bottom:.55rem}
.fm-foot{border-top:1px solid var(--fv-line);display:grid;grid-template-columns:1fr auto 1fr;color:var(--fm-muted);font-size:.9rem}
.fm-window .fm-foot button{display:flex;align-items:center;justify-content:center;gap:.45rem;min-height:42px;padding:.55rem .95rem;border-radius:.55rem;font-weight:500}
.fm-window .fm-back{justify-self:start;color:var(--global-text-color)}
.fm-window .fm-back:disabled{opacity:.42;cursor:default}
.fm-window .fm-next{justify-self:end;color:var(--global-bg-color);background:var(--fv-ac)}
.fm-window .fm-next span{color:inherit}
.fm-window .fm-next:hover{filter:brightness(.91)}
.fm-next svg,.fm-back svg{width:1rem;height:1rem}
@media(max-width:780px){
  .fm-window{width:calc(100% - 1rem);height:calc(100% - 1.5rem);max-height:calc(100dvh - 1.5rem);border-radius:14px}
  .fm-head,.fm-foot{padding:.45rem .7rem}
  .fv .fm-head h2{font-size:1.08rem;padding-left:.2rem}
  .fm-layout{grid-template-columns:minmax(0,1fr);grid-template-rows:auto minmax(0,1fr)}
  .fm-topics{display:none}
  .fm-window .fm-picker{display:block;margin:.75rem .9rem .4rem;border-radius:.5rem;border:1px solid var(--fv-line);padding:.45rem .55rem;min-height:42px;min-width:0;width:calc(100% - 1.8rem);font-size:1rem;color:var(--global-text-color);background-color:var(--fv-card)}
  .fm-panel{padding:.8rem .95rem 1rem}
  .fm-panel h3{font-size:1.28rem}
  .fm-panel .fv-equation{font-size:clamp(.79rem,4.05vw,1rem);padding-left:.45rem}
  .fm-window .fm-foot button{gap:.25rem;padding:.45rem .55rem}
  .fm-foot{font-size:.87rem}
}
@media(max-height:480px){
  .fm-head,.fm-foot{padding:.15rem .65rem}
  .fm-window{height:calc(100% - .5rem);max-height:calc(100dvh - .5rem)}
  .fm-window .fm-picker{margin-top:.25rem;margin-bottom:.1rem;min-height:34px;padding-block:.2rem}
}
.fv .fv-back{margin:1.65rem 0 0;padding-bottom:1.5rem}
.fv #fv-validation{margin:1.5rem 0 .8rem;scroll-margin-top:4.75rem}
.fv-tiles{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.85rem}
.fv-tile{
  position:relative;display:flex;flex-direction:column;align-items:flex-start;justify-content:center;
  text-align:left;gap:.35rem;min-height:5.75rem;padding:1rem 1.1rem;border-radius:12px;
  font:inherit;line-height:1.35;color:inherit;cursor:pointer;background:var(--fv-card);border:1px solid var(--fv-line);
  transition:border-color .16s,background-color .16s
}
.fv-tile b{font-size:1.22rem;font-weight:500;line-height:1.28}
.fv-tile span{font-size:.9rem;opacity:.78}
.fv-tile::before,.fv-tile::after{
  content:"";position:absolute;top:1.82rem;right:1.1rem;width:.9rem;height:1.5px;border-radius:1px;background:var(--fv-ac)
}
.fv-tile::after{transform:rotate(90deg)}
.fv-tile[aria-expanded="true"]::after{display:none}
.fv-tile:hover,.fv-tile[aria-expanded="true"]{border-color:var(--fv-ac)}
.fv-tile[aria-expanded="true"]{background:color-mix(in srgb,var(--fv-ac) 5%,var(--fv-card))}
.fv-tile[aria-expanded="true"] b{color:var(--fv-ac)}
.fv :is(.fv-tile,.fv-picker,.fv-return,.fv-case>summary):focus-visible{outline:2px solid var(--fv-ac);outline-offset:3px}
.fv-panel{margin:1.5rem 0 0;padding:1.35rem 0 0;border-top:1px solid var(--fv-line);scroll-margin-top:3.75rem}
.fv .fv-panel h3{font-size:1.25rem;line-height:1.3;margin:0 0 .6rem;font-weight:400}
.fv .fv-panel h3:has(+ .fv-case){margin:0 0 1rem}
.fv-case{border-top:1px solid var(--fv-line);scroll-margin-top:4.6rem}
.fv-case:last-of-type{border-bottom:1px solid var(--fv-line);margin-bottom:.85rem}
.fv-case>summary{
  display:flex;align-items:center;gap:1rem;cursor:pointer;list-style:none;
  padding:1rem .9rem 1rem .3rem;line-height:1.4;border-radius:.35rem
}
.fv-case>summary::-webkit-details-marker{display:none}
.fv-case>summary::after{
  content:"";flex:none;width:.54rem;height:.54rem;margin-left:auto;border:solid var(--fv-ac);
  border-width:0 1.6px 1.6px 0;transform:rotate(45deg) translate(-15%,-15%)
}
.fv-case[open]>summary::after{transform:rotate(225deg) translate(-15%,-15%)}
.fv-case>summary b{display:block;font-size:1.07rem;font-weight:500}
.fv-case>summary small{display:block;font-size:.91rem;margin-top:.15rem;opacity:.8}
.fv-case>summary:hover{background:color-mix(in srgb,var(--fv-ac) 4%,transparent)}
.fv-case[open]>summary b,.fv-case>summary:hover b{color:var(--fv-ac)}
.fv-study{padding:.25rem .3rem 1.4rem}
.fv-study>:last-child:not(dialog){margin-bottom:0}
.fv-study .fv-switch{display:flex;align-items:center;gap:.8rem;flex-wrap:wrap;font-size:.95rem;font-weight:400;margin:0 0 1.2rem}
.fv-switch .fv-picker{flex:0 1 auto;min-width:0}
.fv-picker{font:inherit;font-size:.95rem;color:inherit;background:var(--fv-card);border:1px solid var(--fv-line);border-radius:.55rem;min-height:2.75rem;padding:.45rem .8rem;max-width:100%;cursor:pointer}
.fv-picker:hover{border-color:var(--fv-ac)}
.fv-return{border:0;background:transparent;color:var(--fv-ac);padding:.6rem 0;font:inherit;font-size:.93rem;cursor:pointer}
.fv-return:hover{text-decoration:underline}
@media(max-width:760px){
  .fv-tiles{gap:.65rem}
  .fv-tile{padding:.85rem .95rem;min-height:5.55rem}
  .fv-tile::before,.fv-tile::after{top:1.65rem;right:.95rem}
  .fv-tile b{font-size:1.12rem}
  .fv-tile span{font-size:.86rem}
  .fv-picker{font-size:1rem}
}
@media(max-width:550px){
  .fv-tiles{grid-template-columns:1fr;gap:.5rem}
  .fv-tile{flex-direction:row;align-items:center;justify-content:space-between;padding:.75rem 2.8rem .75rem .95rem;min-height:3.4rem}
  .fv-tile::before,.fv-tile::after{top:calc(50% - .75px)}
}
@media(max-width:480px){
  .fv-case>summary{padding:.95rem .65rem .95rem 0}
  .fv-study{padding-inline:0}
  .fv-study .fv-switch{gap:.35rem;display:grid}
  .fv-switch .fv-picker{width:100%}
}
@media(max-width:350px){
  .fv-tile{padding-inline:.7rem 2.15rem}
  .fv-tile::before,.fv-tile::after{right:.65rem;width:.8rem}
}
.fv-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
.fv-fig{margin:0;display:flex;flex-direction:column;gap:8px}
.fv-fig .fv-img{background:#fff;border:1px solid var(--fv-line);border-radius:12px;padding:8px;display:flex;align-items:center;justify-content:center;flex:1}
.fv-fig img{display:block;width:100%;height:auto;border-radius:6px}
.fv-fig figcaption{font-size:.86rem;line-height:1.4}
.fv-fig figcaption b{display:block;font-size:.92rem}
.fv-wide{grid-column:1/-1}
/* The zoom library appends these to the body. Keep them above the fixed navigation and footer. */
body > .medium-zoom-overlay{z-index:1040}
body > .medium-zoom-image--opened{z-index:1041}
#back-to-top{bottom:3.25rem!important}
@media(max-width:700px){
  .fv-grid,.fv-example{grid-template-columns:1fr}
  .fv-example{gap:.9rem}
  .fv-fig .fv-img{padding:3px}
  #back-to-top{bottom:3.875rem!important;right:.375rem!important;width:2.25rem!important;height:2.25rem!important}
  #back-to-top svg{margin:calc(1.125rem - 12px) auto 0!important}
}
</style>

<aside class="fv-credit" aria-label="Acknowledgment">
  <p>I’m grateful to <strong>Scott Risdon</strong> for introducing me to <strong>Dr. Nicholas Miller</strong>, who helped me build my first 1D drift-diffusion solver.</p>
</aside>

<p>During my undergraduate research (ECE 499), I developed the original 1D version of FnCAD using Sentaurus-style device region definitions. To model both lateral and vertical carrier transport in HEMTs, I wrote the entire 2D version of FnCAD from scratch. I implemented Fermi Kinetics Transport (FKT) for electron heat flow and added lattice self-heating. I can calculate the Y-parameters in FnCAD. I’m still working on getting a compact model from them that reproduces the measured S-parameters. For the EPFL HEMT, one thing I’m trying to account for is how the source and drain access impedances change with frequency.</p>

<h2 id="fv-electrothermal">Full electrothermal coupling</h2>
<p>With FKT, I alternate between solving the transport equations and the lattice heat equation. I use the power transferred from the electrons to the lattice as the heat source. Each time I update the lattice temperature, the mobility and drain current change, which in turn changes the heat source. The difficulty is getting the current and temperature to converge at the same bias point. For now, I hold the lattice temperature at its DC profile during the FKT small-signal solve. I’m working on solving for the change in lattice temperature due to the AC signal and feeding that change back into the drain current calculation.</p>

<section class="fv-demo" id="fv-demo" aria-labelledby="fv-demo-title">
  <h2 id="fv-demo-title">Example from FnCAD</h2>
  <div class="fc-triggers" role="group" aria-label="180 nm Si MOSFET code examples">
    <button type="button" data-open-code="mesh" aria-controls="fc-window" aria-haspopup="dialog"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 7l-5 5 5 5M17 7l5 5-5 5M14 4l-4 16"/></svg>Meshing code example</button>
    <button type="button" data-open-code="device" aria-controls="fc-window" aria-haspopup="dialog"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 7l-5 5 5 5M17 7l5 5-5 5M14 4l-4 16"/></svg>Device code example</button>
    <button type="button" data-open-code="sim" aria-controls="fc-window" aria-haspopup="dialog"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 7l-5 5 5 5M17 7l5 5-5 5M14 4l-4 16"/></svg>Simulation code example</button>
  </div>

  <figure class="fv-mesh" aria-label="Explore the mesh of a 180 nm silicon MOSFET" data-scale="device">
    <div class="fv-mesh-view">
      <div class="fv-scales" role="group" aria-label="Mesh detail">
        <button type="button" data-scale="device" aria-pressed="true" aria-controls="fv-mesh-caption">Full device</button>
        <button type="button" data-scale="channel" aria-pressed="false" aria-controls="fv-mesh-caption">Channel</button>
        <button type="button" data-scale="edge" aria-pressed="false" aria-controls="fv-mesh-caption">Gate edge</button>
      </div>
      <div class="fv-mesh-window">
        <img src="/assets/img/fncad/si-mosfet-mesh-70nm.png" width="2100" height="1350" alt="Triangular mesh of a silicon transistor, with much finer spacing along the top surface under the gate.">
      </div>
      <div class="fv-dimension" aria-hidden="true"><span>580 nm</span></div>
    </div>
    <figcaption id="fv-mesh-caption" aria-live="polite" aria-atomic="true">
      <div data-detail="device" data-span="580 nm">
        <strong>180 nm silicon MOSFET</strong>
        <p>For this device, I used Delaunay triangulation to generate a mesh consisting of 8,408 nodes and 16,396 triangles. The gate length is 180 nm over a total lateral distance of 580 nm.</p>
        <p>I refined the mesh along the Si/SiO₂ interface and at the source and drain junctions.</p>
      </div>
      <div data-detail="channel" data-span="280 nm" hidden>
        <strong>Channel region</strong>
        <p>For positive gate biases, the electron concentration varies rapidly with depth near the Si/SiO₂ interface. I reduced the vertical mesh spacing in this region to resolve the carrier distribution in the channel.</p>
      </div>
      <div data-detail="edge" data-span="40 nm" hidden>
        <strong>Drain-side gate edge</strong>
        <p>The 40 nm section shows the Si/SiO₂ interface at the drain end of the gate. The blue region corresponds to SiO₂ and the pink region to silicon.</p>
        <p>The polygons superimposed on the triangular mesh are the Voronoi cells used in the finite volume discretization.</p>
      </div>
    </figcaption>
  </figure>
</section>

<dialog id="fc-window" class="fc-window" aria-labelledby="fc-title">
  <div class="fc-head">
    <h2 id="fc-title">180 nm Si MOSFET</h2>
    <button class="fc-close" type="button" aria-label="Close code example" autofocus>
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 5l14 14M19 5 5 19"/></svg>
    </button>
  </div>
  <div class="fc-choices" role="group" aria-label="Python examples">
    <button type="button" data-code="mesh" aria-controls="fc-mesh" aria-pressed="false">Meshing</button>
    <button type="button" data-code="device" aria-controls="fc-device" aria-pressed="false">Device</button>
    <button type="button" data-code="sim" aria-controls="fc-sim" aria-pressed="false">Simulation</button>
  </div>
  <div class="fc-body">
    <div id="fc-mesh" class="fc-example" hidden>
      <p>I set the maximum mesh spacing to 30 nm and reduced it to 0.5 nm at the Si/SiO₂ interface.</p>
      <pre tabindex="0" aria-label="Meshing Python code"><code data-example="mesh">Fg = <span class="fc-n">1.5</span>
maxlen = <span class="fc-k">lambda</span> x, y: (<span class="fc-cont" data-indent="    "></span><span class="fc-n">0.5</span>*nm + <span class="fc-n">0.4</span>*np.abs(y))&#10;
d.<span class="fc-f">mesh</span>(h_max=<span class="fc-n">30</span>*nm, refine=[
    dict(x=(xS2 - <span class="fc-n">20</span>*nm, xD1 + <span class="fc-n">20</span>*nm), <span class="fc-cont" data-indent="         "></span>y=(-<span class="fc-n">60</span>*nm, <span class="fc-n">0</span>),
         hx=<span class="fc-n">5</span>*nm/Fg,
         hy=<span class="fc-k">lambda</span> x, y: np.minimum(<span class="fc-cont" data-indent="             "></span><span class="fc-n">3</span>*nm/Fg, maxlen(x, y))),
    dict(x=(<span class="fc-n">0</span>, xD2), y=(-<span class="fc-n">10</span>*nm, <span class="fc-n">0</span>), <span class="fc-cont" data-indent="         "></span>hx=<span class="fc-n">10</span>*nm/Fg,
         hy=<span class="fc-k">lambda</span> x, y: np.minimum(<span class="fc-cont" data-indent="             "></span><span class="fc-n">1</span>*nm/Fg, maxlen(x, y))),
    dict(x=(xD1 - <span class="fc-n">30</span>*nm, xD1 + <span class="fc-n">30</span>*nm),
         y=(-(Xj + <span class="fc-n">30</span>*nm), <span class="fc-n">0</span>), <span class="fc-cont" data-indent="         "></span>hx=<span class="fc-n">4</span>*nm, hy=<span class="fc-n">4</span>*nm),
    dict(x=(xS2, xD1), y=(<span class="fc-n">0</span>, tox), <span class="fc-cont" data-indent="         "></span>hx=<span class="fc-n">5</span>*nm, hy=tox/<span class="fc-n">6</span>)
])</code></pre>
    </div>
    <div id="fc-device" class="fc-example" hidden>
      <p>I used a gate length of 180 nm, an oxide thickness of 3.5 nm and a junction depth of 70 nm. The source, drain and bulk contacts are ohmic.</p>
      <pre tabindex="0" aria-label="Device Python code"><code data-example="device">Xj = <span class="fc-n">70</span>*nm
WF_GATE = <span class="fc-n">4.08</span>
sd = <span class="fc-k">lambda</span> x, y: np.where(
    (y &gt; -Xj - <span class="fc-n">1e-15</span>) &amp;
    ((x &lt; xS2 + <span class="fc-n">1e-15</span>) | (x &gt; xD1 - <span class="fc-n">1e-15</span>)),
    Nsd, <span class="fc-n">0.0</span>)&#10;
d = <span class="fc-f">FnCAD</span>(statistics=<span class="fc-s">"fermi-dirac"</span>, <span class="fc-cont" data-indent="          "></span>max_step=<span class="fc-n">0.1</span>,
          driving_force=<span class="fc-s">"quasi-fermi"</span>)&#10;
d.<span class="fc-f">region</span>(<span class="fc-s">"Si"</span>, x=(<span class="fc-n">0</span>, xD2), <span class="fc-cont" data-indent="         "></span>y=(-Hsub, <span class="fc-n">0</span>),
         Na=Na, Nd=sd, **SI)
d.<span class="fc-f">region</span>(<span class="fc-s">"SiO2"</span>, x=(xS2, xD1), <span class="fc-cont" data-indent="         "></span>y=(<span class="fc-n">0</span>, tox))&#10;
d.<span class="fc-f">contact</span>(<span class="fc-s">"gate"</span>, <span class="fc-s">"gate"</span>, <span class="fc-cont" data-indent="          "></span>workfunction=WF_GATE,
          x=(xS2, xD1), y=(tox, tox))
d.<span class="fc-f">contact</span>(<span class="fc-s">"source"</span>, <span class="fc-s">"ohmic"</span>, <span class="fc-cont" data-indent="          "></span>x=(<span class="fc-n">0</span>, xS2), y=(<span class="fc-n">0</span>, <span class="fc-n">0</span>))
d.<span class="fc-f">contact</span>(<span class="fc-s">"drain"</span>, <span class="fc-s">"ohmic"</span>, <span class="fc-cont" data-indent="          "></span>x=(xD1, xD2), y=(<span class="fc-n">0</span>, <span class="fc-n">0</span>))
d.<span class="fc-f">contact</span>(<span class="fc-s">"bulk"</span>, <span class="fc-s">"ohmic"</span>, <span class="fc-cont" data-indent="          "></span>x=(<span class="fc-n">0</span>, xD2), y=(-Hsub, -Hsub))</code></pre>
    </div>
    <div id="fc-sim" class="fc-example" hidden>
      <p>For each gate bias, I solved for equilibrium and swept the drain voltage from 0 to 1.2 V in 50 mV steps.</p>
      <pre tabindex="0" aria-label="Simulation Python code"><code data-example="sim">VG_LIST = (<span class="fc-n">0.3</span>, <span class="fc-n">0.6</span>, <span class="fc-n">0.9</span>, <span class="fc-n">1.2</span>)
VD = np.round(<span class="fc-cont" data-indent="    "></span>np.arange(<span class="fc-n">0.0</span>, <span class="fc-n">1.2001</span>, <span class="fc-n">0.05</span>), <span class="fc-n">3</span>)
results = []&#10;
<span class="fc-k">for</span> vg <span class="fc-k">in</span> VG_LIST:
    d = <span class="fc-f">build</span>()
    d.<span class="fc-f">equilibrium</span>()
    d.<span class="fc-f">bias</span>(gate=vg)
    df = d.<span class="fc-f">sweep</span>(<span class="fc-s">"drain"</span>, VD)&#10;
    results.append(dict(
        VG=vg, <span class="fc-cont" data-indent="        "></span>VD=df[<span class="fc-s">"V_drain"</span>].tolist(),
        ID_uA_um=(<span class="fc-cont" data-indent="          "></span>df[<span class="fc-s">"I_drain"</span>] * <span class="fc-n">1e3</span>).tolist()
    ))</code></pre>
    </div>
  </div>
  <div class="fc-foot">
    <small>Python excerpt · si_mosfet_180nm.py</small>
    <button type="button" class="fc-copy">
      <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="8" y="8" width="12" height="13" rx="2"/><path d="M15 5V4a1 1 0 0 0-1-1H4a1 1 0 0 0-1 1v11a1 1 0 0 0 1 1h1"/></svg>
      <span role="status">Copy code</span>
    </button>
  </div>
</dialog>

<h2>Numerical implementation</h2>
<p>In FnCAD, I discretized Poisson’s equation and the electron and hole continuity equations using the finite volume method. I used the Scharfetter–Gummel scheme to calculate the current densities between adjacent nodes.</p>

<button type="button" class="fv-math" id="fncad-math" aria-haspopup="dialog" aria-controls="fm-window">
  <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M14 3h7v7M21 3l-8 8M3 14v7h7M3 21l8-8"/></svg>
  Walk through the math
</button>

<dialog id="fm-window" class="fm-window" aria-labelledby="fm-title">
  <div class="fm-head">
    <h2 id="fm-title">The math behind FnCAD</h2>
    <button type="button" class="fm-close" aria-label="Close walkthrough">
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 5l14 14M19 5 5 19"/></svg>
    </button>
  </div>
  <div class="fm-layout">
    <div class="fm-topics" role="tablist" aria-label="Math topics" aria-orientation="vertical">
      <button type="button" role="tab" id="fm-t1" aria-controls="fm-poisson" aria-selected="true"><span aria-hidden="true">01</span>Poisson’s equation</button>
      <button type="button" role="tab" id="fm-t2" aria-controls="fm-dd" aria-selected="false" tabindex="-1"><span aria-hidden="true">02</span>Drift–diffusion</button>
      <button type="button" role="tab" id="fm-t3" aria-controls="fm-sg" aria-selected="false" tabindex="-1"><span aria-hidden="true">03</span>Scharfetter–Gummel</button>
      <button type="button" role="tab" id="fm-t4" aria-controls="fm-fkt" aria-selected="false" tabindex="-1"><span aria-hidden="true">04</span>Fermi kinetics</button>
      <button type="button" role="tab" id="fm-t5" aria-controls="fm-heat" aria-selected="false" tabindex="-1"><span aria-hidden="true">05</span>Self-heating</button>
    </div>
    <select class="fm-picker" aria-label="Choose a math topic">
      <option>1. Poisson’s equation</option>
      <option>2. Drift–diffusion</option>
      <option>3. Scharfetter–Gummel</option>
      <option>4. Fermi kinetics transport</option>
      <option>5. Electrothermal self-heating</option>
    </select>

    <section class="fm-panel" id="fm-poisson" role="tabpanel" aria-labelledby="fm-h1" tabindex="0">
      <h3 id="fm-h1">Electrostatic potential and electric field</h3>
      <p>I solve Poisson’s equation to obtain the electrostatic potential \(\phi\) at each node of the mesh.</p>
      <p><strong>Count the charge.</strong> Holes \(p\) and ionized donors \(N_D^+\) contribute positive charge. Electrons \(n\) and ionized acceptors \(N_A^-\) contribute negative charge. With \(q\) the positive elementary charge, the net charge per unit volume is</p>
      <div class="fv-equation">
        \[ \rho=q\left(p-n+N_D^+-N_A^-\right). \]
      </div>
      <p><strong>Solve Poisson’s equation.</strong> The charge distribution, permittivity \(\varepsilon\) and boundary conditions at the contacts determine the potential. The electric field points down the potential gradient.</p>
      <div class="fv-equation">
        \[ -\nabla\cdot(\varepsilon\nabla\phi)=\rho \]
        \[ \mathbf E=-\nabla\phi \]
      </div>
      <p>On an edge of length \(L\) from \(i\) to \(j\), the field component is approximately \(-(\phi_j-\phi_i)/L\). I use this field component to calculate the drift current.</p>
      <p class="fv-reading"><a href="https://www.iue.tuwien.ac.at/phd/cervenka/node18.html" target="_blank" rel="noopener noreferrer">TU Wien · Semiconductor equations</a></p>
    </section>

    <section class="fm-panel" id="fm-dd" role="tabpanel" aria-labelledby="fm-h2" tabindex="0" hidden>
      <h3 id="fm-h2">Drift and diffusion currents</h3>
      <p>The electric field drives drift. A gradient in carrier density drives diffusion. I use conventional current, so the diffusion terms for electrons and holes have opposite signs.</p>
      <div class="fv-equation">
        \[ \mathbf J_n=q\mu_n n\mathbf E+qD_n\nabla n \]
        \[ \mathbf J_p=q\mu_p p\mathbf E-qD_p\nabla p \]
      </div>
      <p><strong>Relate diffusion to mobility.</strong> For the classical, isothermal case with Boltzmann statistics, the Einstein relation connects each diffusivity \(D\) to its mobility \(\mu\). The thermal voltage \(V_T\) is about 25.9 mV at 300 K.</p>
      <div class="fv-equation">
        \[ D=\mu V_T,\qquad V_T=\frac{k_B T}{q} \]
      </div>
      <p><strong>Conserve charge.</strong> At steady state, the currents in each cell must balance carrier generation \(G\) and recombination \(R\).</p>
      <div class="fv-equation">
        \[ \nabla\cdot\mathbf J_n=q(R-G) \]
        \[ \nabla\cdot\mathbf J_p=q(G-R) \]
      </div>
      <p>I evaluate the current densities at the shared faces of adjacent Voronoi cells.</p>
    </section>

    <section class="fm-panel" id="fm-sg" role="tabpanel" aria-labelledby="fm-h3" tabindex="0" hidden>
      <h3 id="fm-h3">Current across one mesh edge</h3>
      <p>I measure distance \(x\) along one edge, taking \(i\to j\) as the positive direction. I scale position by the edge length \(L\) and voltage by \(V_T\).</p>
      <div class="fv-equation">
        \[ s=\frac{x}{L},\qquad u=\frac{\phi_j-\phi_i}{V_T} \]
      </div>
      <p>For the Scharfetter–Gummel discretization I take the potential to be linear, so the field is \(-uV_T/L\). With constant mobilities and current densities along the edge I can integrate both equations exactly.</p>
      <details>
        <summary>Derive the two edge currents</summary>
        <p>Substituting the field and \(D=\mu V_T\) into the current equations gives</p>
        <div class="fv-equation">
          \[ \frac{dn}{ds}-u n=\frac{LJ_{n,ij}}{qD_n} \]
          \[ \frac{dp}{ds}+u p=-\frac{LJ_{p,ij}}{qD_p}. \]
        </div>
        <p>I multiply the electron equation by \(e^{-us}\). The left side becomes the derivative of \(ne^{-us}\). Integrating from \(n(0)=n_i\) to \(n(1)=n_j\) gives</p>
        <div class="fv-equation">
          \[ n_j e^{-u}-n_i=\frac{LJ_{n,ij}}{qD_n}\frac{1-e^{-u}}{u}. \]
        </div>
        <p>For holes the integrating factor is \(e^{us}\), so the same procedure gives</p>
        <div class="fv-equation">
          \[ p_j e^u-p_i=-\frac{LJ_{p,ij}}{qD_p}\frac{e^u-1}{u}. \]
        </div>
        <p>Both expressions can be written in terms of the Bernoulli function.</p>
      </details>
      <p>The Bernoulli function \(B\) weights each endpoint. At zero voltage drop its limit is \(B(0)=1\).</p>
      <div class="fv-equation">
        \[ B(u)=\frac{u}{e^u-1} \]
        \[ J_{n,ij}=\frac{qD_n}{L}\big[n_j B(u)-n_i B(-u)\big] \]
        \[ J_{p,ij}=\frac{qD_p}{L}\big[p_i B(u)-p_j B(-u)\big] \]
      </div>
      <p>I multiply each current density by the shared Voronoi face area and sum around the cell. The carrier densities that satisfy those balances also set the charge in Poisson’s equation.</p>
      <p><strong>Equilibrium check.</strong> If \(n_j=n_i e^u\), then \(B(-u)=e^u B(u)\) makes the electron current vanish exactly.</p>
      <p class="fv-reading"><a href="https://arxiv.org/pdf/1601.00813#page=7" target="_blank" rel="noopener noreferrer">Finite-volume fluxes · Equations 32–34</a></p>
    </section>

    <section class="fm-panel" id="fm-fkt" role="tabpanel" aria-labelledby="fm-h4" tabindex="0" hidden>
      <h3 id="fm-h4">Electron energy transport</h3>
      <p>For the AlGaN/GaN HEMT, I implemented Fermi Kinetics Transport (FKT) following the formulation of Tunga et al.</p>
      <p><strong>Fermi–Dirac distribution.</strong> I measure kinetic energy \(w\) and the quasi-Fermi level \(\zeta=F_n-E_C\) from the conduction band edge \(E_C\). At electron temperature \(T_e\), the occupation probability is</p>
      <div class="fv-equation">
        \[ f(w)=\frac{1}{1+\exp\!\left(\frac{w-\zeta}{k_B T_e}\right)}. \]
      </div>
      <p>With density of states \(g(w)\), I get electron density \(n\) and kinetic energy density \(W_e\) from two integrals.</p>
      <div class="fv-equation">
        \[ n=\int_0^\infty g(w)f(w)\,dw \]
        \[ W_e=\int_0^\infty w\,g(w)f(w)\,dw \]
      </div>
      <p>The ratio \(W_e/n\) gives the mean kinetic energy per electron.</p>
      <details>
        <summary>Derive the current and kinetic energy flux</summary>
        <p>For the constant-mobility, parabolic-band example in Tunga et al., I can write their equations 12 and 13 in terms of energy moments. I need one more integral, weighted by \(w^2\).</p>
        <div class="fv-equation">
          \[ M_2=\int_0^\infty w^2g(w)f(w)\,dw \]
          \[ \mathbf J_n=\mu_n\left(n\nabla E_C+\tfrac23\nabla W_e\right) \]
          \[ \mathbf S_e^{\rm kin}=-\frac{\mu_n}{q}\left(W_e\nabla E_C+\tfrac25\nabla M_2\right) \]
        </div>
        <p><strong>Back to drift–diffusion.</strong> For a dilute gas in three dimensions at uniform temperature, \(W_e=3nk_BT/2\). In a uniform material \(\nabla E_C=q\mathbf E\). Substitution gives</p>
        <div class="fv-equation">
          \[ \mathbf J_n=q\mu_n n\mathbf E+\mu_n k_BT\nabla n. \]
        </div>
        <p>Using \(D_n=\mu_n k_BT/q\) recovers the electron current from step 2.</p>
      </details>
      <details>
        <summary>Follow the energy across a mesh edge</summary>
        <p>In the FKT formulation of Tunga et al., \(\Gamma_{i\to j}\) counts electrons crossing per unit area per second and \(K_{i\to j}\) is their kinetic energy flux. Subtracting the reverse flows gives</p>
        <div class="fv-equation">
          \[ J_{n,ij}=-q(\Gamma_{i\to j}-\Gamma_{j\to i}) \]
          \[ S^{\rm kin}_{ij}=K_{i\to j}-K_{j\to i}. \]
        </div>
        <p>Electrons arriving at the next node exchange energy as they settle into the local distribution. For a forward flux \(X\), write \(\Delta_T X=X(T_{e,i})-X(T_{e,j})\), evaluated at the source’s \(\zeta_i\). The forward electronic heat flux is</p>
        <div class="fv-equation">
          \[ H_{i\to j}=\Delta_T K_{i\to j}-\zeta_i\,\Delta_T\Gamma_{i\to j}. \]
        </div>
        <p>Swapping \(i\) and \(j\) gives the reverse term. Adding the net heat flux to the kinetic energy flux gives the total electron energy flux across this face.</p>
        <div class="fv-equation">
          \[ S_{e,ij}=S^{\rm kin}_{ij}+H_{i\to j}-H_{j\to i} \]
        </div>
        <p>The calculated electron temperature depends on the formulation used for electron heat flow.</p>
      </details>
      <p class="fv-reading"><a href="https://arxiv.org/pdf/2208.03576#page=4" target="_blank" rel="noopener noreferrer">Tunga et al. · FKT fluxes, equations 12–20</a></p>
    </section>

    <section class="fm-panel" id="fm-heat" role="tabpanel" aria-labelledby="fm-h5" tabindex="0" hidden>
      <h3 id="fm-h5">Electrothermal self-heating</h3>
      <p>To account for self-heating, I solve for the lattice temperature \(T_L\) in addition to the electron temperature \(T_e\).</p>
      <p><strong>Power density.</strong> At steady state in a uniform material, I start with the electrical power density \(\mathbf J_n\cdot\mathbf E\). Subtracting the net outward electron energy flow per unit volume leaves the power density \(Q_{eL}\) transferred to the crystal.</p>
      <div class="fv-equation">
        \[ Q_{eL}=\mathbf J_n\cdot\mathbf E-\nabla\cdot\mathbf S_e \]
      </div>
      <details>
        <summary>Estimate electron–lattice energy transfer</summary>
        <p>One common approximation lets the electron energy relax toward its equilibrium value at the local lattice temperature, keeping \(n\) fixed. The energy relaxation time is \(\tau_E\).</p>
        <div class="fv-equation">
          \[ Q_{eL}\approx\frac{W_e-W_{\rm eq}(n,T_L)}{\tau_E} \]
        </div>
        <p>For a three-dimensional parabolic band in the nondegenerate limit, the mean kinetic energy is \(3k_BT/2\). In that limit the expression reduces to</p>
        <div class="fv-equation">
          \[ Q_{eL}\approx\frac{3n k_B}{2\tau_E}(T_e-T_L). \]
        </div>
        <p>This transfer leaves the electron energy balance and enters the lattice heat equation. Adding electrical power again would count heating twice.</p>
      </details>
      <p><strong>Lattice heat equation.</strong> With electron heating as the only source and thermal conductivity \(\kappa_L\), the steady-state heat equation is</p>
      <div class="fv-equation">
        \[ -\nabla\cdot(\kappa_L\nabla T_L)=Q_{eL}. \]
      </div>
      <details>
        <summary>Balance heat across the mesh</summary>
        <p>Take a Voronoi cell of volume \(V_i\). Each neighboring cell shares a face of area \(A_{ij}\) at a node spacing \(L_{ij}\). If the lattice temperatures are \(T_i\) and \(T_j\), the thermal conductance and the steady heat balance are</p>
        <div class="fv-equation">
          \[ G_{ij}^{\rm th}=\frac{\kappa_{ij}A_{ij}}{L_{ij}} \]
          \[ \sum_j G_{ij}^{\rm th}(T_i-T_j)=Q_{eL,i}V_i. \]
        </div>
        <p>Here \(\kappa_{ij}\) is the effective conductivity between the nodes. The left side is the power leaving the cell in watts. A heat sink can set a boundary temperature, while an insulated boundary carries zero heat flux.</p>
      </details>
      <p>With FKT, I solve for the current and electron energy at a given lattice temperature, then use the resulting heat source to update \(T_L\). I repeat this at the same bias until the temperature profile converges. In the FKT small-signal calculation, I currently hold this profile fixed.</p>
      <p class="fv-reading">The <a href="https://arxiv.org/pdf/2208.03576#page=3" target="_blank" rel="noopener noreferrer">GaN benchmark</a> held the lattice at 300 K. For self-heating simulations, I couple the lattice heat equation to the transport equations. See <a href="https://iue.tuwien.ac.at/phd/ayalew/node52.html" target="_blank" rel="noopener noreferrer">TU Wien’s lattice heat equation</a>.</p>
    </section>

  </div>
  <div class="fm-foot">
    <button type="button" class="fm-back" disabled><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M19 12H5m6-6-6 6 6 6"/></svg>Previous</button>
    <span class="fm-count" aria-live="polite" aria-atomic="true">1 of 5</span>
    <button type="button" class="fm-next"><span>Next</span><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"/></svg></button>
  </div>
</dialog>

<h2 id="fv-validation">Validation results</h2>
<p>For the 180 nm silicon MOSFET, my drain currents differed from Sentaurus by <strong>6.2% on average</strong> across 96 bias points. I didn’t fit any parameters to the Sentaurus curves.</p>
<p class="fv-note">I calibrated some of the III-nitride (III-N) models using carrier mobilities and sheet charge densities reported in the cited papers. For the silicon FETs, I used the specified device parameters and solved the transport equations directly without any calibration.</p>
<div class="fv-tiles" role="group" aria-labelledby="fv-validation">
  <button class="fv-tile" type="button" aria-expanded="false" aria-controls="fv-gan">
    <b>GaN</b><span>4 devices · 11 plots</span>
  </button>
  <button class="fv-tile" type="button" aria-expanded="false" aria-controls="fv-si">
    <b>Silicon</b><span>4 devices · 5 views</span>
  </button>
  <button class="fv-tile" type="button" aria-expanded="false" aria-controls="fv-algan">
    <b>AlGaN</b><span>2 devices · 2 plots</span>
  </button>
</div>

<section class="fv-panel" id="fv-gan" aria-labelledby="fv-gan-title" hidden>
<h3 id="fv-gan-title">Choose a GaN device</h3>
<details class="fv-case" name="fv-gan-cases" id="fv-drdo">
  <summary><span><b>Raychaudhuri et al. · 0.15 μm AlGaN/GaN HEMT</b><small>DRDO · Device structure, output and transfer characteristics</small></span></summary>
  <div class="fv-study">
    <figure class="fv-device fv-device-wide">
      <img data-zoomable src="/assets/img/fncad/drdo-algan-fig1.jpg" width="847" height="451" loading="lazy" alt="DRDO AlGaN/GaN HEMT cross section and top-view scanning electron micrograph. The 0.15 μm gate sits above a 25 nm AlGaN barrier and the electron channel in GaN.">
      <figcaption>
        <strong>Device cross section and SEM image</strong>
        <p>I used the 0.15 μm AlGaN/GaN HEMT reported by Raychaudhuri et al. The dashed line indicates the location of the two-dimensional electron gas (2DEG).</p>
        <a class="fv-source" href="https://iopscience.iop.org/article/10.1088/1402-4896/ad32ff" target="_blank" rel="noopener noreferrer">Raychaudhuri et al., Figure 1 <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
      </figcaption>
    </figure>
    <figure class="fv-fig fv-dc">
      <figcaption>
        <b>DC output characteristics</b>
        I swept the drain bias from 0 to 10 V for gate biases ranging from 0 to −5 V in steps of −0.5 V. The solid lines correspond to FnCAD simulations and the red crosses to measurements reported in <a href="https://iopscience.iop.org/article/10.1088/1402-4896/ad32ff" target="_blank" rel="noopener noreferrer">Raychaudhuri et al., <span class="text-nowrap">Figure 2(a)</span></a> at 2, 5 and 9 V.
      </figcaption>
      <div class="fv-img">
        <img data-zoomable src="/assets/img/fncad/drdo-algan-dc-iv.png" width="1410" height="810" loading="lazy" alt="DC output curves for the DRDO AlGaN/GaN HEMT. At 9 V drain bias, current falls from about 1,200 to 130 mA/mm as the gate voltage drops from 0 to −5 V. Red crosses mark the published data at 2, 5 and 9 V.">
      </div>
    </figure>
    <figure class="fv-fig fv-dc" id="fv-drdo-transfer">
      <figcaption>
        <b>DRDO transfer curve at 2 V drain bias</b>
        I swept the gate bias from −6 to 0 V at a fixed drain bias of 2 V. The blue curve corresponds to my simulation and the red crosses to measurements reported in <a href="https://iopscience.iop.org/article/10.1088/1402-4896/ad32ff" target="_blank" rel="noopener noreferrer">Raychaudhuri et al., <span class="text-nowrap">Figure 2(b)</span></a>.
      </figcaption>
      <div class="fv-img">
        <img data-zoomable src="/assets/img/fncad/drdo-algan-transfer-2v.png" width="1185" height="735" loading="lazy" alt="DRDO AlGaN/GaN HEMT transfer curve at 2 V drain bias. Simulated drain current rises from nearly zero at −5 V gate bias to 648 mA/mm at 0 V. At −3 V the simulation gives about 480 mA/mm and the measured value is about 420 mA/mm.">
      </div>
    </figure>
  </div>
</details>

<details class="fv-case" name="fv-gan-cases" id="fv-tunga">
  <summary><span><b>Tunga et al. · 0.2 μm AlGaN/GaN HEMT</b><small>Illinois &amp; Michigan State University · Electron temperature, drain current and transient self-heating</small></span></summary>
  <div class="fv-study">
    <figure class="fv-device fv-heat">
      <img data-zoomable src="/assets/img/fncad/tunga-algan-gan-hemt.png" width="893" height="450" loading="lazy" alt="Tunga et al.’s AlGaN/GaN HEMT cross section. The 0.2 μm gate lies 0.3 μm from the source and 0.5 μm from the drain. A 20 nm AlGaN barrier sits above 2 μm of GaN on 50 μm of SiC.">
      <figcaption>
        <strong>Device cross section</strong>
        <p>I simulated the AlGaN/GaN HEMT shown in <a href="https://arxiv.org/pdf/2208.03576#page=5">Figure 1 of Tunga et al.</a> The device has a gate length of 0.2 μm and a 20 nm AlGaN barrier.</p>
        <p>The drain-side gate edge is at x&nbsp;=&nbsp;1&nbsp;μm. I held the lattice temperature at 300 K for the 10 V and 50 V simulations.</p>
      </figcaption>
    </figure>
    <div class="fv-scales" data-plot-switch role="group" aria-label="Tunga et al. Fermi kinetics comparisons" hidden>
      <button type="button" aria-pressed="true" aria-controls="fv-10">Electron temperature · 10&nbsp;V</button>
      <button type="button" aria-pressed="false" aria-controls="fv-50">Electron temperature · 50&nbsp;V</button>
      <button type="button" aria-pressed="false" aria-controls="fv-tunga-iv">Drain current (I–V)</button>
      <button type="button" aria-pressed="false" aria-controls="fv-tunga-heating">Electron self-heating</button>
    </div>
    <div aria-live="polite" aria-atomic="true">
      <figure class="fv-example" id="fv-10">
        <img data-zoomable loading="lazy" src="/assets/img/fncad/gan_te_10V.png" width="1335" height="810" alt="Electron temperature along the AlGaN/GaN HEMT channel at 10 V drain bias and 0 V gate bias. The red FnCAD curve peaks slightly above the black crosses from Tunga et al. at x = 1 μm.">
        <figcaption>
          <p>At V<sub>DS</sub> = <strong>10 V</strong> and V<sub>GS</sub> = 0 V, both electron temperature profiles peak at the drain-side gate edge. I get about <strong>4,700 K</strong> in FnCAD (red line), compared with about <strong>4,600 K</strong> in the FKT simulation from <a href="https://arxiv.org/pdf/2208.03576#page=7" target="_blank" rel="noopener noreferrer">Figure 8 of Tunga et al.</a> (black crosses).</p>
        </figcaption>
      </figure>
      <figure class="fv-example" id="fv-50" hidden>
        <img data-zoomable loading="lazy" src="/assets/img/fncad/gan_te_50V.png" width="1335" height="810" alt="Electron temperature along the channel at 50 V drain bias and 0 V gate bias. The red FnCAD curve peaks below the black crosses from Tunga et al. near 1.06 μm and stays above them beyond 1.5 μm.">
        <figcaption>
          <p>At V<sub>DS</sub> = <strong>50 V</strong> and V<sub>GS</sub> = 0 V, I get a peak electron temperature of about <strong>18,300 K</strong> at x&nbsp;=&nbsp;1.06&nbsp;μm, compared with <strong>20,500 K</strong> in <a href="https://arxiv.org/pdf/2208.03576#page=8" target="_blank" rel="noopener noreferrer">Figure 11 of Tunga et al.</a> Near the drain (x&nbsp;&gt;&nbsp;1.5&nbsp;μm), I suspect FnCAD overestimates electron heating. I’m working on improving the high-field transport model.</p>
        </figcaption>
      </figure>
      <figure class="fv-example" id="fv-tunga-iv" hidden>
        <img data-zoomable loading="lazy" src="/assets/img/fncad/gan_iv_fkt.png" width="1335" height="810" alt="AlGaN/GaN HEMT drain current versus drain voltage at gate biases from 0 to −4 V in 1 V steps. The FnCAD curves rise above the Tunga et al. crosses at higher drain voltages, particularly at −2 and −3 V gate bias.">
        <figcaption>
          <p>I compared my FnCAD results (solid lines) with the FKT results in <a href="https://arxiv.org/pdf/2208.03576#page=6" target="_blank" rel="noopener noreferrer">Figure 7 of Tunga et al.</a> (crosses). At V<sub>GS</sub> = −2 V and V<sub>DS</sub> = 10 V, I get about <strong>690 mA/mm</strong> compared with <strong>600 mA/mm</strong> in their simulation.</p>
        </figcaption>
      </figure>
      <div id="fv-tunga-heating" hidden>
        <div class="fv-times" data-plot-switch role="group" aria-label="Elapsed time" hidden>
          <span aria-hidden="true">Elapsed time</span>
          <button type="button" aria-pressed="true" aria-controls="fv-tunga-end">1,000&nbsp;ps</button>
          <button type="button" aria-pressed="false" aria-controls="fv-tunga-early">130&nbsp;ps</button>
        </div>
        <figure class="fv-fig fv-dc" id="fv-tunga-end">
          <figcaption>I ramped V<sub>DS</sub> from 0 to 1 V over <strong>1,000 ps</strong> with V<sub>GS</sub> = 0 V. As in <a href="https://arxiv.org/pdf/2208.03576#page=10" target="_blank" rel="noopener noreferrer">Figure 13 of Tunga et al.</a>, I set the energy transfer from the electrons to the lattice to zero. Both simulations show the highest electron temperature at the drain-side gate edge. I get about <strong>1,167 K</strong> in FnCAD (left) compared with <strong>1,081 K</strong> in their FKT simulation (right).</figcaption>
          <div class="fv-img">
            <img data-zoomable src="/assets/img/fncad/tunga-self-heating-1000ps.png" width="1813" height="834" loading="lazy" alt="Electron temperature versus channel position and depth at 1,000 ps. FnCAD on the left and Tunga et al. on the right share a temperature scale in kelvin. Both maps peak near x = 1 μm at the AlGaN/GaN interface.">
          </div>
        </figure>
        <figure class="fv-fig fv-dc" id="fv-tunga-early" hidden>
          <figcaption>At <strong>130 ps</strong> (V<sub>DS</sub> = 0.13 V), I get a peak electron temperature of about <strong>356 K</strong> in FnCAD (left) compared with <strong>329 K</strong> for the FKT result in <a href="https://arxiv.org/pdf/2208.03576#page=10" target="_blank" rel="noopener noreferrer">Figure 14 of Tunga et al.</a> (right). I used a narrower temperature scale here to show the variation across the channel.</figcaption>
          <div class="fv-img">
            <img data-zoomable src="/assets/img/fncad/tunga-self-heating-early.png" width="1813" height="840" loading="lazy" alt="Electron temperature versus channel position and depth at 130 ps. Both maps peak near x = 1 μm. The region of elevated temperature extends deeper into the GaN in FnCAD on the left than in Tunga et al. on the right.">
          </div>
        </figure>
      </div>
    </div>
  </div>
</details>

<details class="fv-case" name="fv-gan-cases" id="fv-epfl">
  <summary><span><b>Gur et al. · 45 nm DFE GaN HEMT</b><small>EPFL · Output and transfer characteristics, preliminary RF results</small></span></summary>
  <div class="fv-study">
    <div class="fv-scales" data-plot-switch role="group" aria-label="EPFL DFE HEMT results" hidden>
      <button type="button" aria-pressed="true" aria-controls="fv-epfl-dc">Structure and DC curves</button>
      <button type="button" aria-pressed="false" aria-controls="fv-epfl-rf">Small-signal (in progress)</button>
    </div>
    <div id="fv-epfl-dc">
      <figure class="fv-device fv-device-wide">
        <img data-zoomable src="/assets/img/fncad/epfl-dfe-fig1a.png" width="1200" height="786" loading="lazy" alt="Cross section of the EPFL DFE HEMT. The T-gate sits between the Ti/Au source and Ni/Au drain extensions. The blue line marks the 2DEG in GaN beneath the InAlN barrier.">
        <figcaption>
          <strong>DFE HEMT cross section</strong>
          <p>The displacement-field-enhanced (DFE) HEMT has a 45 nm gate and a 5 nm InAlN barrier. The ohmic contacts (Ω) are 2 μm apart. The Ti/Au and Ni/Au Schottky extensions leave a 0.5 μm gap around the gate.</p>
          <a class="fv-source" href="https://doi.org/10.1109/LED.2026.3738902" target="_blank" rel="noopener noreferrer">Gur et al., Figure 1(a) <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
        </figcaption>
      </figure>
      <figure class="fv-fig fv-dc">
        <figcaption>
          <b>DC output characteristics</b>
          I compared my FnCAD simulations (solid lines) with the measurements from EPFL (crosses) in <a href="https://doi.org/10.1109/LED.2026.3738902" target="_blank" rel="noopener noreferrer">Figure 2(b) of Gur et al.</a> At V<sub>GS</sub> = 0 V and V<sub>DS</sub> = 3 V, FnCAD overestimates the drain current by about 90 mA/mm.
        </figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/epfl-dfe-hemt.png" width="1131" height="663" loading="lazy" style="max-width:800px" alt="DC output curves for the EPFL DFE GaN HEMT at gate biases from −5 to 1 V. At a gate bias of 1 V, the simulated drain current peaks near 2,240 mA/mm.">
        </div>
      </figure>
      <figure class="fv-fig fv-dc" id="fv-epfl-transfer">
        <figcaption>
          <b>Transfer characteristics at V<sub>DS</sub> = 6 V</b>
          I swept the gate voltage from −4 to 1 V at a fixed drain bias of 6 V. The red line shows my FnCAD simulation and the black circles show the measured drain currents from <a href="https://doi.org/10.1109/LED.2026.3738902" target="_blank" rel="noopener noreferrer">Gur et al., Figure 2</a>.
        </figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/epfl-dfe-transfer-6v.png" width="1185" height="885" loading="lazy" alt="EPFL DFE HEMT transfer curve at a drain bias of 6 V. Drain current rises from nearly zero at a gate bias of −4 V to about 2,180 mA/mm at 1 V. The simulation falls slightly below the measurement at −1 V.">
        </div>
      </figure>
    </div>
    <div id="fv-epfl-rf" hidden>
      <figure class="fv-device">
        <img data-zoomable src="/assets/img/fncad/epfl-dfe-smith.png" width="557" height="590" loading="lazy" alt="Smith chart for the DFE HEMT. Red dashed FnCAD curves track the black measurement points along most of the upper arc but deviate below the horizontal axis.">
        <figcaption>
          <strong>Small-signal extraction is incomplete.</strong>
          <p>I can calculate the Y-parameters in FnCAD. I haven’t been able to convert them into a compact model that matches the measured S-parameters over the full frequency range.</p>
          <p>One difficulty with the DFE HEMT is that the source and drain access impedances vary with frequency. I’m working on incorporating this dependence into the model.</p>
          <p>You can see the mismatch just below the real axis of the Smith chart. The measured points (black) form a nearly horizontal line where my simulation (red) predicts an arc.</p>
        </figcaption>
      </figure>
    </div>
  </div>
</details>

<details class="fv-case" name="fv-gan-cases" id="fv-werquin">
  <summary><span><b>Werquin et al. · 1.5 μm planar AlGaN/GaN HEMT</b><small>imec and CNRS · DC output characteristics</small></span></summary>
  <div class="fv-study">
    <figure class="fv-device">
      <img data-zoomable src="/assets/img/fncad/werquin-gan-fig1.png" width="1296" height="800" loading="lazy" alt="Werquin et al., Figure 1. Planar HEMT with a 21 nm AlGaN barrier on 4.5 μm of GaN grown on sapphire. Argon-implanted regions on either side isolate the device.">
      <figcaption>
        <strong>Device cross section</strong>
        <p>I simulated the 1.5 μm gate device from Werquin et al. The gate is centered in the 3.5 μm gap between the source and drain. The 21 nm Al<sub>0.28</sub>Ga<sub>0.72</sub>N barrier sits on 4.5 μm of GaN grown on sapphire.</p>
        <a class="fv-source" href="https://doi.org/10.6092/unibo/amsacta/1045" target="_blank" rel="noopener noreferrer">Werquin et al., Figure 1 <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
      </figcaption>
    </figure>
    <figure class="fv-fig fv-dc">
      <figcaption>
        <b>DC output characteristics</b>
        I compared my FnCAD results (solid lines) with the measurements in <a href="https://amsacta.unibo.it/id/eprint/1045/1/GA042767.PDF#page=2" target="_blank" rel="noopener noreferrer">Figure 3 of Werquin et al.</a> (crosses). I wanted to sweep to higher drain voltages, but three sweeps stopped early at the 650 K limit on the acoustic phonon temperature. The red circles mark the last points I could simulate. At those biases, the electric field in parts of the device already exceeded the range of the GaN transport data I had for my 3D crystal model.
      </figcaption>
      <div class="fv-img">
        <img data-zoomable src="/assets/img/fncad/werquin-gan-dc.png" width="1365" height="795" loading="lazy" style="max-width:800px" alt="FnCAD and measured drain current versus drain voltage for gate biases from −5 to 2 V. Red circles mark the last simulated drain voltages of 26 V, 33 V and 44 V at gate biases of 0 V, −1 V and −2 V, respectively.">
      </div>
    </figure>
  </div>
</details>
<button type="button" class="fv-return">↑ Back to materials</button>
</section>

<section class="fv-panel" id="fv-si" aria-labelledby="fv-si-title" hidden>
<h3 id="fv-si-title">Silicon validation</h3>
<details class="fv-case" name="fv-si-cases" id="fv-mos">
  <summary><span><b>180 nm MOSFET</b><small>Drain current and simulation mesh</small></span></summary>
  <div class="fv-study">
    <label class="fv-switch">View
      <select class="fv-picker">
        <option value="mos">Drain current</option>
        <option value="mesh">Mesh</option>
      </select>
    </label>
    <figure class="fv-device">
      <img data-zoomable src="/assets/img/fncad/si-mosfet-180nm.png" width="681" height="327" loading="lazy" alt="Silicon MOSFET cross section with a 180 nm polysilicon gate and ohmic contacts to the n⁺ source and drain. The source and drain are doped at 5 × 10¹⁸ cm⁻³ and the p-type silicon at 1 × 10¹⁷ cm⁻³.">
      <figcaption>
        <strong>180 nm silicon MOSFET</strong>
        <p data-view="mos">I compared my FnCAD results with <a href="https://github.com/Alisama20/MOSFET-TCAD-Sentaurus/tree/master/data" target="_blank" rel="noopener noreferrer">A. S. Amari Rabah’s Sentaurus data</a> at gate biases of 0.3, 0.6, 0.9 and 1.2 V.</p>
        <p data-view="mos">At a drain bias of 1.2 V and a gate bias of 0.3 V, I obtained 65.3 μA/μm compared with 74.1 μA/μm in Sentaurus. At a gate bias of 1.2 V, the corresponding currents were 477.3 and 467.8 μA/μm.</p>
        <p data-view="mesh" hidden>I generated a Delaunay mesh consisting of <strong>16,396 triangles</strong> and <strong>8,408 nodes</strong>.</p>
        <p data-view="mesh" hidden>I used the Voronoi cell surrounding each node as the control volume for the continuity equations.</p>
      </figcaption>
    </figure>
    <div class="fv-grid" data-view="mos">
      <figure class="fv-fig fv-wide" id="fv-mos-output" style="scroll-margin-top:5rem">
        <div class="fv-img"><img data-zoomable src="/assets/img/fncad/si-mosfet-fncad-vs-sentaurus.svg" alt="Drain current versus drain voltage for the 180 nm silicon MOSFET. Solid lines show FnCAD and crosses show Sentaurus at gate biases of 0.3, 0.6, 0.9 and 1.2 V." width="1365" height="795" loading="lazy" style="max-width:800px"></div>
        <figcaption>
          <b>Drain current at four gate voltages</b>
          The solid lines show my FnCAD results. The crosses show selected points from the Sentaurus data.<br>
          I used the same junction depth (70 nm) and gate work function (4.08 eV) as in the <a href="https://github.com/Alisama20/MOSFET-TCAD-Sentaurus/blob/master/sentaurus/gtree.dat#L7-L14" target="_blank" rel="noopener noreferrer">Sentaurus simulation</a>.<br>
          I used the mean absolute percentage difference across four gate biases, excluding zero drain bias. Since the two solvers used different drain voltage steps, I linearly interpolated the Sentaurus currents at the drain voltages I used in FnCAD.
        </figcaption>
      </figure>
    </div>
    <div class="fv-grid" data-view="mesh" hidden>
    <figure class="fv-fig fv-wide"><div class="fv-img"><img data-zoomable src="/assets/img/fncad/si-mosfet-mesh-70nm.png" alt="The MOSFET mesh at three scales, showing finer triangles and control volumes along the channel and near the drain." width="2100" height="1350" loading="lazy"></div><figcaption><b>MOSFET mesh</b>Full device, channel and drain junction, and Si/SiO₂ interface at the drain-side gate edge.</figcaption></figure>
    </div>
  </div>
</details>
<details class="fv-case" name="fv-si-cases" id="fv-eisenbeiser">
  <summary><span><b>Eisenbeiser silicon devices</b><small>MOS capacitor C–V · PMOS and NMOS output curves</small></span></summary>
  <div class="fv-study">
    <div class="fv-scales" data-plot-switch role="group" aria-label="Eisenbeiser silicon device" hidden>
      <button type="button" aria-pressed="true" aria-controls="fv-si-moscap">MOS capacitor</button>
      <button type="button" aria-pressed="false" aria-controls="fv-si-pmos">PMOS</button>
      <button type="button" aria-pressed="false" aria-controls="fv-si-nmos">NMOS</button>
    </div>
    <div id="fv-si-moscap">
      <figure class="fv-device">
        <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-moscap-section.svg" width="1520" height="720" loading="lazy" alt="Schematic cross section of the 400 μm square MOS capacitor. A Cr₂N/a-Si electrode sits above 11 nm of SrTiO₃ on boron-doped silicon with an aluminum back contact.">
        <figcaption>
          <strong>MOS capacitor schematic</strong>
          <p>Eisenbeiser et al. grew 11 nm of SrTiO<sub>3</sub> on p-type silicon. They extracted the C–V curve from measurements on a 400 μm × 400 μm capacitor at 100 and 200 kHz.</p>
          <div class="fv-eisen-links">
            <a class="fv-source" href="https://doi.org/10.1063/1.126023" target="_blank" rel="noopener noreferrer">Eisenbeiser et al., Figure 2 <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
            <button type="button" aria-haspopup="dialog" aria-controls="fv-eisen-tem">View interface TEM</button>
          </div>
        </figcaption>
      </figure>
      <figure class="fv-fig fv-dc">
        <figcaption>At V<sub>G</sub> = −2 V, I get a capacitance per unit area of about 0.029 pF/μm² in FnCAD (solid line). The measured value is about 0.031 pF/μm² (crosses).</figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-moscap.png" width="1335" height="810" loading="lazy" alt="Eisenbeiser silicon MOS capacitor. The simulated and measured C–V curves fall sharply near a gate voltage of −1 V and approach zero above −0.5 V.">
        </div>
      </figure>
    </div>
    <div id="fv-si-pmos" hidden>
      <figure class="fv-device">
        <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-pmos-section.svg" width="1520" height="720" loading="lazy" alt="PMOS schematic cross section with p⁺ source and drain regions in a silicon n-well, Al–Si contacts and a TaN/a-Si gate over 11 nm of SrTiO₃.">
        <figcaption>
          <strong>PMOS cross section (schematic)</strong>
          <p>The PMOS has p⁺ source and drain regions in an n-well. Eisenbeiser et al. report a 2 μm × 10 μm gate and an effective channel length of 1.2 μm.</p>
          <div class="fv-eisen-links">
            <a class="fv-source" href="https://doi.org/10.1063/1.126023" target="_blank" rel="noopener noreferrer">Eisenbeiser et al., Figure 3 <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
            <button type="button" aria-haspopup="dialog" aria-controls="fv-eisen-tem">View interface TEM</button>
          </div>
        </figcaption>
      </figure>
      <figure class="fv-fig fv-dc">
        <figcaption>I simulated the PMOS at gate biases of −1, −1.5 and −2 V. At V<sub>GS</sub> = V<sub>DS</sub> = −2 V, I get about −105 mA/mm in FnCAD (solid line). The measured current is about −101 mA/mm (crosses).</figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-pmos.png" width="1090" height="637" loading="lazy" alt="Eisenbeiser silicon PMOS output curves. At a drain voltage of −2 V, the measured drain currents are about −17, −54 and −101 mA/mm for gate biases of −1, −1.5 and −2 V.">
        </div>
      </figure>
    </div>
    <div id="fv-si-nmos" hidden>
      <figure class="fv-device">
        <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-nmos-section.svg" width="1520" height="720" loading="lazy" alt="NMOS schematic cross section with n⁺ source and drain regions in a silicon p-well, Al–Si contacts and a TaN/a-Si gate over 11 nm of SrTiO₃.">
        <figcaption>
          <strong>NMOS cross section (schematic)</strong>
          <p>The NMOS has n⁺ source and drain regions in a p-well. Eisenbeiser et al. report a 2 μm × 10 μm gate and an effective channel length of 1.2 μm.</p>
          <div class="fv-eisen-links">
            <a class="fv-source" href="https://doi.org/10.1063/1.126023" target="_blank" rel="noopener noreferrer">Eisenbeiser et al., Figure 3 <svg viewBox="0 0 20 20" aria-hidden="true"><path d="M5 15 15 5M5 5h10v10"/></svg></a>
            <button type="button" aria-haspopup="dialog" aria-controls="fv-eisen-tem">View interface TEM</button>
          </div>
        </figcaption>
      </figure>
      <figure class="fv-fig fv-dc">
        <figcaption>I simulated the NMOS at gate biases of 0, 0.5 and 1 V. At V<sub>GS</sub> = 1 V and V<sub>DS</sub> = 2 V, I get about 250 mA/mm in FnCAD (solid line). The measured current is about 245 mA/mm (crosses).</figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/eisenbeiser-si-nmos.png" width="1092" height="637" loading="lazy" alt="Eisenbeiser silicon NMOS output curves. At a drain voltage of 2 V, the measured drain currents are about 9, 94 and 245 mA/mm for gate biases of 0, 0.5 and 1 V.">
        </div>
      </figure>
    </div>
    <dialog class="fv-tem" id="fv-eisen-tem" aria-labelledby="fv-tem-title">
      <form method="dialog"><span id="fv-tem-title">SrTiO<sub>3</sub>/Si interface</span><button aria-label="Close micrograph" autofocus>×</button></form>
      <figure>
        <img src="/assets/img/fncad/eisenbeiser-fig1-tem.jpg" width="824" height="1337" loading="lazy" alt="Cross-sectional transmission electron micrograph showing a 7 Å amorphous layer between crystalline SrTiO₃ and silicon.">
        <figcaption>The transmission electron micrograph shows an amorphous layer about 0.7 nm thick between the SrTiO<sub>3</sub> and silicon. <a href="https://doi.org/10.1063/1.126023" target="_blank" rel="noopener noreferrer">Eisenbeiser et al., Figure 1</a></figcaption>
      </figure>
    </dialog>
  </div>
</details>
<button type="button" class="fv-return">↑ Back to materials</button>
</section>

<section class="fv-panel" id="fv-algan" aria-labelledby="fv-algan-title" hidden>
  <h3 id="fv-algan-title">AlGaN validation</h3>
  <details class="fv-case" name="fv-algan-cases" id="fv-chen">
    <summary><span><b>UW–Madison AlGaN-channel HEMT</b><small>Chen et al. · 180 nm gate · DC output characteristics</small></span></summary>
    <div class="fv-study">
      <figure class="fv-device fv-chen">
        <img data-zoomable src="/assets/img/fncad/chen-algan-fig1a.png" width="980" height="1208" loading="lazy" alt="Chen et al., Figure 1(a). Reverse-graded AlGaN beneath the source and drain contacts sits above the AlGaN barrier and a 130 nm AlGaN channel.">
        <figcaption>
          <strong>Device cross section</strong>
          <p>As shown in <a href="https://doi.org/10.1109/TED.2025.3584738" target="_blank" rel="noopener noreferrer">Figure 1(a)</a>, Chen et al. used a 20 nm reverse-graded AlGaN layer beneath the source and drain to form the ohmic contacts. The Al<sub>0.84</sub>Ga<sub>0.16</sub>N barrier was originally 22 nm thick. After etching, the barrier in the gate and access regions was 20 nm thick in one device and 15 nm in the other. I suspect part of the discrepancy in the drain current comes from how I modeled transport in the Al<sub>0.62</sub>Ga<sub>0.38</sub>N channel. I found very little transport data online for this composition, and since I don’t have a 3D crystal model for AlGaN, I estimated the missing parameters by linearly interpolating between GaN and AlN. I also left out dynamic trapping and other effects in these devices. I had to make assumptions about how mobility varies with temperature since I couldn’t determine that from the paper.</p>
        </figcaption>
      </figure>
      <div class="fv-scales" data-plot-switch role="group" aria-label="Barrier thickness after etching" hidden>
        <button type="button" aria-pressed="true" aria-controls="fv-chen-20">20 nm barrier</button>
        <button type="button" aria-pressed="false" aria-controls="fv-chen-15">15 nm barrier</button>
      </div>
      <figure class="fv-fig fv-dc" id="fv-chen-20">
        <figcaption>The solid lines are my FnCAD results and the crosses are measurements from <a href="https://doi.org/10.1109/TED.2025.3584738" target="_blank" rel="noopener noreferrer">Figure 2 of Chen et al.</a> At V<sub>GS</sub> = −6 V and V<sub>DS</sub> = 10 V, I get about 36 mA/mm compared with the measured 60 mA/mm.</figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/chen-algan-20nm.png" width="1131" height="637" loading="lazy" style="max-width:800px" alt="20 nm barrier. FnCAD and measured drain currents at gate biases of 0, −3 and −6 V. At 0 V gate bias, the measured current drops more than the simulation above 12 V drain bias.">
        </div>
      </figure>
      <figure class="fv-fig fv-dc" id="fv-chen-15" hidden>
        <figcaption>The solid lines are my FnCAD results and the crosses are measurements from <a href="https://doi.org/10.1109/TED.2025.3584738" target="_blank" rel="noopener noreferrer">Figure 2 of Chen et al.</a> At V<sub>GS</sub> = 0 V, I get a peak drain current of about 440 mA/mm compared with the measured 460 mA/mm.</figcaption>
        <div class="fv-img">
          <img data-zoomable src="/assets/img/fncad/chen-algan-15nm.png" width="1131" height="637" loading="lazy" style="max-width:800px" alt="15 nm barrier. FnCAD and measured drain currents at gate biases of 0, −3 and −6 V. At −6 V the simulation gives nearly zero current throughout the drain sweep.">
        </div>
      </figure>
    </div>
  </details>
  <button type="button" class="fv-return">↑ Back to materials</button>
</section>
<p class="fv-back"><a href="/projects/">← All projects</a></p>

<script>
(function () {
  var root = document.getElementById("fv");
  var codeWindow = root.querySelector("#fc-window");
  var codeButtons = codeWindow.querySelectorAll("[data-code]");
  var codeCopy = codeWindow.querySelector(".fc-copy");
  var copyLabel = codeCopy.querySelector("span");
  var codeOpener, selectedCode, copyTimer;
  function selectCode(key) {
    clearTimeout(copyTimer);
    copyLabel.textContent = "Copy code";
    codeButtons.forEach(function (button) {
      var show = button.dataset.code === key;
      var example = document.getElementById(button.getAttribute("aria-controls"));
      button.setAttribute("aria-pressed", String(show));
      example.hidden = !show;
      if (show) selectedCode = example.querySelector("code");
    });
    codeWindow.querySelector(".fc-body").scrollTop = 0;
  }
  root.querySelectorAll("[data-open-code]").forEach(function (button) {
    button.addEventListener("click", function () {
      codeOpener = button;
      selectCode(button.dataset.openCode);
      codeWindow.showModal();
    });
  });
  codeButtons.forEach(function (button) {
    button.addEventListener("click", function () { selectCode(button.dataset.code); });
  });
  codeWindow.querySelector(".fc-close").addEventListener("click", function () { codeWindow.close(); });
  codeWindow.addEventListener("click", function (event) {
    if (event.target !== codeWindow) return;
    var box = codeWindow.getBoundingClientRect();
    if (event.clientX < box.left || event.clientX > box.right ||
        event.clientY < box.top || event.clientY > box.bottom) codeWindow.close();
  });
  codeWindow.addEventListener("close", function () {
    clearTimeout(copyTimer);
    codeOpener.focus({ preventScroll: true });
  });
  codeCopy.addEventListener("click", async function () {
    var target = selectedCode;
    try {
      await navigator.clipboard.writeText(target.textContent);
      if (target !== selectedCode || !codeWindow.open) return;
      copyLabel.textContent = "Copied";
    } catch (err) {
      if (target !== selectedCode || !codeWindow.open) return;
      var selection = window.getSelection();
      var range = document.createRange();
      range.selectNodeContents(target);
      selection.removeAllRanges();
      selection.addRange(range);
      copyLabel.textContent = "Text selected";
    }
    clearTimeout(copyTimer);
    copyTimer = setTimeout(function () { copyLabel.textContent = "Copy code"; }, 2200);
  });

  var opener = root.querySelector("#fncad-math");
  var modal = root.querySelector("#fm-window");
  var tabs = Array.from(modal.querySelectorAll('[role="tab"]'));
  var pages = tabs.map(function (tab) { return document.getElementById(tab.getAttribute("aria-controls")); });
  var picker = modal.querySelector(".fm-picker");
  var previous = modal.querySelector(".fm-back");
  var next = modal.querySelector(".fm-next");
  var current = 0;
  function topic(index) {
    current = index;
    tabs.forEach(function (tab, i) {
      var active = i === current;
      tab.setAttribute("aria-selected", String(active));
      tab.tabIndex = active ? 0 : -1;
      pages[i].hidden = !active;
    });
    picker.selectedIndex = current;
    previous.disabled = current === 0;
    var last = current === pages.length - 1;
    next.querySelector("span").textContent = last ? "Done" : "Next";
    next.querySelector("svg").toggleAttribute("hidden", last);
    modal.querySelector(".fm-count").textContent = (current + 1) + " of " + pages.length;
    pages[current].scrollTop = 0;
  }
  function focusTopic() {
    (picker.getClientRects().length ? picker : tabs[current]).focus({ preventScroll: true });
  }
  opener.addEventListener("click", function () {
    modal.showModal();
    focusTopic();
  });
  modal.querySelector(".fm-close").addEventListener("click", function () { modal.close(); });
  modal.addEventListener("click", function (event) {
    if (event.target !== modal) return;
    var rect = modal.getBoundingClientRect();
    if (event.clientX < rect.left || event.clientX > rect.right ||
        event.clientY < rect.top || event.clientY > rect.bottom) modal.close();
  });
  modal.addEventListener("close", function () {
    opener.focus({ preventScroll: true });
  });
  tabs.forEach(function (tab, index) {
    tab.addEventListener("click", function () { topic(index); });
    tab.addEventListener("keydown", function (event) {
      var destination = {
        ArrowDown: (index + 1) % tabs.length,
        ArrowUp: (index + tabs.length - 1) % tabs.length,
        Home: 0, End: tabs.length - 1
      }[event.key];
      if (typeof destination !== "number") return;
      event.preventDefault();
      topic(destination);
      tabs[destination].focus();
    });
  });
  picker.addEventListener("change", function () { topic(picker.selectedIndex); });
  previous.addEventListener("click", function () {
    if (current === 0) return;
    topic(current - 1);
    if (previous.disabled) focusTopic();
  });
  next.addEventListener("click", function () {
    if (current < pages.length - 1) {
      topic(current + 1);
    } else {
      modal.close();
      topic(0);
      modal.querySelectorAll("details[open]").forEach(function (step) { step.open = false; });
    }
  });

  var mesh = root.querySelector(".fv-mesh");
  var scales = mesh.querySelectorAll(".fv-scales button");
  var meshImage = mesh.querySelector("img");
  var meshLabels = {
    device: meshImage.alt,
    channel: "Fine mesh at the surface of the channel and around the drain junction under the right edge of the gate.",
    edge: "Overlapping Delaunay triangles and Voronoi cells at the interface between the blue oxide and pink silicon."
  };
  scales.forEach(function (button) {
    button.addEventListener("click", function () {
      var scale = button.dataset.scale;
      mesh.dataset.scale = scale;
      meshImage.alt = meshLabels[scale];
      scales.forEach(function (option) {
        option.setAttribute("aria-pressed", String(option === button));
      });
      mesh.querySelectorAll("[data-detail]").forEach(function (caption) {
        caption.hidden = caption.dataset.detail !== scale;
        if (!caption.hidden) mesh.querySelector(".fv-dimension span").textContent = caption.dataset.span;
      });
    });
  });

  var interfaceTEM = root.querySelector("#fv-eisen-tem");
  root.querySelectorAll('[aria-controls="fv-eisen-tem"]').forEach(function (trigger) {
    trigger.addEventListener("click", function () { interfaceTEM.showModal(); });
  });
  interfaceTEM.addEventListener("click", function (event) {
    if (event.target !== interfaceTEM) return;
    var rect = interfaceTEM.getBoundingClientRect();
    if (event.clientX < rect.left || event.clientX > rect.right ||
        event.clientY < rect.top || event.clientY > rect.bottom) interfaceTEM.close();
  });
  root.querySelectorAll("[data-plot-switch]").forEach(function (group) {
    var choices = group.querySelectorAll("button");
    function showPlot(selected) {
      choices.forEach(function (choice) {
        var on = choice === selected;
        choice.setAttribute("aria-pressed", String(on));
        document.getElementById(choice.getAttribute("aria-controls")).hidden = !on;
      });
    }
    choices.forEach(function (choice) {
      choice.addEventListener("click", function () { showPlot(choice); });
    });
    showPlot(choices[0]);
    group.hidden = false;
  });
  var materials = root.querySelector("#fv-validation");
  var tiles = root.querySelectorAll(".fv-tile");
  function showMaterial(active) {
    tiles.forEach(function (tile) {
      var open = tile === active;
      var panel = document.getElementById(tile.getAttribute("aria-controls"));
      tile.setAttribute("aria-expanded", String(open));
      panel.hidden = !open;
      if (!open) {
        panel.querySelectorAll(".fv-case[open]").forEach(function (entry) { entry.open = false; });
      }
    });
  }
  tiles.forEach(function (tile) {
    var panel = document.getElementById(tile.getAttribute("aria-controls"));
    tile.addEventListener("click", function () {
      var opening = panel.hidden;
      showMaterial(opening ? tile : null);
      if (!opening) return;
      var last = panel.querySelector(".fv-case:last-of-type") || panel;
      var bottom = last.getBoundingClientRect().bottom;
      if (bottom > window.innerHeight - 64) {
        var fits = bottom - materials.getBoundingClientRect().top <= window.innerHeight - 144;
        (fits ? materials : panel).scrollIntoView({ block: "start" });
      }
    });
    var entries = panel.querySelectorAll(".fv-case");
    entries.forEach(function (entry) {
      entry.addEventListener("toggle", function () {
        if (!entry.open || panel.hidden) return;
        // Older browsers may not group details by name.
        entries.forEach(function (other) {
          if (other !== entry) other.open = false;
        });
        var top = entry.getBoundingClientRect().top;
        if (top < 65 || top > window.innerHeight * .25) {
          entry.scrollIntoView({ block: "start" });
        }
      });
      var select = entry.querySelector(".fv-picker");
      if (!select) return;
      function showComparison() {
        entry.querySelectorAll("[data-view]").forEach(function (item) {
          item.toggleAttribute("hidden", item.getAttribute("data-view") !== select.value);
        });
      }
      select.addEventListener("change", showComparison);
      showComparison();
    });
    var back = panel.querySelector(".fv-return");
    if (back) back.addEventListener("click", function () {
      showMaterial(null);
      tile.focus({ preventScroll: true });
      materials.scrollIntoView({ block: "start" });
    });
  });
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
