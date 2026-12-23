---
layout: page
permalink: /publications/
title: Research
description: Publications and preprints. 
nav: true
nav_order: 2
---

<style>
  .double-spaced-list li {
    margin-bottom: 1em; /* Creates the space effect between items */
  }
  .double-spaced-list li:last-child {
    margin-bottom: 0; /* Prevents extra spacing at the bottom of the list */
  }
  .pub-list {
    list-style: none;
    padding-left: 0;
  }

  .pub-list li {
    position: relative;
    padding-left: 85px; /* adjust if you use wider labels */
    margin-bottom: 1.2em;
  }

  /* Default box (Journals): light teal background, intense teal text & border */
  .pub-list li::before {
    content: attr(data-label);
    position: absolute;
    left: 0;
    top: 2px;
    padding: 1px 6px;
    border: 1px solid #00695c;
    border-radius: 4px;      /* set to 0 for sharp corners */
    background-color: #e0f2f1;
    color: #00695c;
    font-size: 0.8em;
    font-weight: 600;
    line-height: 1.4;
    white-space: nowrap;
  }
  /* arXiv preprints: light pink background, dark pink text & border */
  .pub-list li[data-label="arXiv"]::before {
    border-color: #ad1457;
    background-color: #fce4ec;
    color: #ad1457;
  }
  h4 {
    margin-bottom: 1em; /* adjust to 1em, 20px, etc. */
  }
</style>

#### <u>Model-based and bundle methods</u>

<ul class="pub-list">
  <li data-label="JOTA">
    <strong>Weak convexity and approximate subdifferentials</strong><br>
    Wim van Ackooij, <u>Felipe Atenas</u>, and Claudia Sagastizábal<br>
    <em>Journal of Optimization Theory and Applications</em> 203, 1686–1709, 2024<br>
    [<a href="https://doi.org/10.1007/s10957-024-02551-x">publication</a>] [<a href="https://optimization-online.org/?p=25318">preprint</a>]
  </li>

  <li data-label="SIOPT">
    <strong>A unified analysis of descent sequences in weakly convex optimization, including convergence rates for bundle methods</strong><br>
    <u>Felipe Atenas</u>, Claudia Sagastizábal, Paulo JS Silva, and Mikhail Solodov<br>
    <em>SIAM Journal on Optimization</em> 33(1), 89-115, 2023<br>
    [<a href="https://doi.org/10.1137/21M1465445">publication</a>] [<a href="https://optimization-online.org/?p=18426">preprint</a>]
  </li>

  <li data-label="JCA">
    <strong>A bundle-like progressive hedging algorithm</strong><br>
    <u>Felipe Atenas</u> and Claudia Sagastizábal<br>
    <em>Journal of Convex Analysis</em>, 30(2), 453-479, 2023<br>
    [<a href="https://www.heldermann.de/JCA/JCA30/JCA302/jca30027.htm">publication</a>] [<a href="https://hal.science/hal-03738298/document">preprint</a>]
  </li>
</ul>

#### <u>Maximally monotone operator splitting methods</u>

<ul class="pub-list">
  <li data-label="arXiv">
    <strong>Primal-dual line search for splitting algorithms beyond Lipschitz continuity</strong><br>
    <u>Felipe Atenas</u>, Luis Briceño-Arias, Patricio Guerrero, and Fernando Roldán<br>
    <em>arXiv preprint</em> arXiv:2611.37894, 2026<br>
    [<a href="https://arxiv.org/abs/2611.37894">preprint</a>]
  </li>

  <li data-label="arXiv">
    <strong>Linear convergence of relocated fixed-point iterations</strong><br>
    <u>Felipe Atenas</u>, Farhana Ahmed Simi, and Matthew K Tam<br>
    <em>arXiv preprint</em> arXiv:2512.12954, 2025<br>
    [<a href="https://arxiv.org/abs/2512.12954">preprint</a>]
  </li>

  <li data-label="OJMO">
    <strong>Variable stepsize distributed forward-backward splitting methods as relocated fixed-point iterations</strong><br>
    <u>Felipe Atenas</u>, Minh N Dao, and Matthew K Tam<br>
    <em>arXiv preprint</em> arXiv:2601.15531, 2026 (accepted for publication in OJMO)<br>
    [<a href="https://arxiv.org/abs/2601.15531">preprint</a>]
  </li>

  <li data-label="SIOPT">
    <strong>Relocated fixed-point iterations with applications to variable stepsize resolvent splitting</strong><br>
    <u>Felipe Atenas</u>, Heinz H Bauschke, Minh N Dao, and Matthew K Tam<br>
    <em>SIAM Journal on Optimization</em>, 36(3), 1297-1325, 2026<br>
    [<a href="https://doi.org/10.1137/25M1776810">publication</a>] [<a href="https://epubs.siam.org/eprint/K2YAHQPJPRXFSZAQUGWD/full">ePrint (free access)</a>] [<a href="https://doi.org/10.48550/arXiv.2507.07428">preprint</a>]
  </li>
</ul>

#### <u>Distributed optimisation methods</u>

<ul class="pub-list">
  <li data-label="arXiv">
    <strong>Primal-dual forward-reflected splitting with linesearch for distributed min-max problems under local Lipschitz smoothness</strong><br>
    <u>Felipe Atenas</u>, Minh N. Dao, Matthew K. Tam, and David Torregrosa-Belén<br>
    <em>arXiv preprint</em> arXiv:2610.23518, 2026<br>
    [<a href="https://doi.org/10.48550/arXiv.2610.23518">preprint</a>]
  </li>

  <li data-label="JOGO">
    <strong>A distributed proximal splitting method with linesearch for locally Lipschitz gradients</strong><br>
    <u>Felipe Atenas</u>, Minh N Dao, and Matthew K Tam<br>
    <em>Journal of Global Optimization</em>, 2025<br>
    [<a href="https://doi.org/10.1007/s10898-025-01544-y">publication</a>] [<a href="https://arxiv.org/abs/2410.15583">preprint</a>]
  </li>
</ul>

#### <u>Nonconvex proximal splitting methods</u>

<ul class="pub-list">
  <li data-label="arXiv">
    <strong>Splitting methods for nonconvex optimization in the absence of smoothness and weak convexity</strong><br>
    <u>Felipe Atenas</u> and Mikhail Solodov<br>
    <em>arXiv preprint</em> arXiv:2611.35197, 2026<br>
    [<a href="https://arxiv.org/abs/2611.35197">preprint</a>]
  </li>

  <li data-label="arXiv">
    <strong>Splitting methods for nonconvex optimisation: convergence and saddle point avoidance through shadow sequences</strong><br>
    <u>Felipe Atenas</u><br>
    <em>arXiv preprint</em> arXiv:2512.20433, 2025<br>
    [<a href="https://doi.org/10.48550/arXiv.2512.20433">preprint</a>]
  </li>

  <li data-label="MATRIX">
    <strong>A relaxed version of Ryu’s three-operator splitting method for structured nonconvex optimization</strong><br>
    Jan Harold Alcantara and <u>Felipe Atenas</u><br>
    <em>MATRIX Annals</em>, 2026<br>
    [<a href="https://www.matrix-inst.org.au/wp_Matrix2016/wp-content/uploads/2025/2025_Lindstrom/Alcantara.pdf">pre-publication</a>] [<a href="https://arxiv.org/abs/2504.07364">preprint</a>]
  </li>

  <li data-label="COAP">
    <strong>Understanding the Douglas–Rachford splitting method through the lenses of Moreau-type envelopes</strong><br>
    <u>Felipe Atenas</u><br>
    <em>Computational Optimization and Applications</em> 90, 881–910, 2025<br>
    [<a href="https://doi.org/10.1007/s10589-024-00646-9">publication</a>] [<a href="https://arxiv.org/abs/2303.16394">preprint</a>]
  </li>
</ul>

#### <u>Stochastic nonconvex proximal optimisation</u>

<ul class="pub-list">
  <li data-label="arXiv">
    <strong>A line search proximal subgradient method for nonconvex stochastic optimization</strong><br>
    <u>Felipe Atenas</u>, Alejandro Jofré, Pedro Pérez-Aros, and David Torregrosa-Belén<br>
    <em>Optimization Online preprint</em>, 2026<br>
    [<a href="https://optimization-online.org/?p=36058">preprint</a>]
  </li>
  <li data-label="arXiv">
    <strong>Lower- and upper-C2 integrands: a structured class of functions for stochastic nonconvex optimization</strong><br>
    <u>Felipe Atenas</u>, Alejandro Jofré, Pedro Pérez-Aros, and David Torregrosa-Belén<br>
    <em>arXiv preprint</em> arXiv:2610.37629, 2026<br>
    [<a href="https://arxiv.org/abs/2610.37629v1">preprint</a>]
  </li>
</ul>

<h3><u>PhD Thesis</u></h3>
- **Proximal decomposition methods for optimization problems with structure**\
  <u>Felipe Atenas</u>, 2023\
  [<a href="https://hdl.handle.net/20.500.12733/14634">thesis</a>]

### <u>Technical reports</u>
- **Impact of demand response programs in unit-commitment problems in energy optimization**\
  Caio Costa de Barros Pimentel Luke, Danielle Freitas, <u>Felipe Atenas</u>, Luigi Viola, Tiago Lino Bello, Claudia Sagastizábal, Juan Pablo Luna, André Luiz Diniz,    Carlos Henrique Sabóia, and Luı́s Fernando Cerqueira. *Mathematics in Industry Reports*, 2021\
  [<a href="https://www.cambridge.org/engage/miir/article-details/6114f74845805dcab985f079">report</a>]

