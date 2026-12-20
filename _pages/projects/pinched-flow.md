---
title: "Pinched Flow Fractionation"
layout: single
permalink: /projects/pinched-flow/
classes: wide
excerpt: "A 25 × 75 mm microfluidic chip designed to separate two sizes of polyethylene beads using a focused stream and a curved divider."
header:
  teaser: /assets/projects/pinched-flow/mold.jpg
---
<link rel="stylesheet" href="/assets/projects/sls-truck/project.css">
<div class="truck-study" markdown="0">
<div class="ts-top"><a href="/portfolio/">← Portfolio</a><span class="ts-label">CHBE 4200 · Vat Photopolymerization</span></div>
<figure>
<a href="/assets/projects/pinched-flow/mold.jpg"><img src="/assets/projects/pinched-flow/mold.jpg" alt="Fusion model of the mold showing two inlet posts on the left, a centered pinch, a curved divider and three collection posts on the right" width="1680" height="1092" fetchpriority="high"></a>
<figcaption>Autodesk Fusion · The raised pattern forms channels in the cast silicone. The five posts form openings for the tubing.</figcaption>
</figure>
<header><p>How can a channel wide enough for both sizes of bead send them to different outlets? This mold pairs a 0.40 mm pinch with a second expansion to separate 53–63 µm and 125–150 µm polyethylene beads on a glass slide.</p></header>
<nav aria-label="Project sections"><a href="#principle">Flow separation</a><a href="#geometry">Channel dimensions</a><a href="#model">3D model</a><a href="#fabrication">Fabrication</a><a href="#scale">Design limits</a></nav>
<section id="principle">
<div class="ts-label">01 / Flow separation</div>
<h2>Two bead sizes against one wall</h2>
<p>The upper inlet carries beads. A faster buffer stream from below squeezes the sample against the upper wall of the pinch. A large bead’s center sits farther from that wall than a small bead’s center. As the channel widens, the streamlines through those centers spread apart.</p>
<p>One application is grading polymer microspheres into two size fractions while keeping both suspended. A screen would retain the larger beads for a separate recovery step. Pinched flow lets both fractions leave continuously in liquid, as <a href="https://doi.org/10.1021/ac049863r">Yamada, Nakashima and Seki</a> demonstrated with polymer microbeads.</p>
<p>In <a href="https://doi.org/10.1063/1.3028652">enhanced pinched flow fractionation</a>, the lower path carries away much of the buffer. The upper path widens again so the bead stream has more room to spread before collection.</p>
</section>
<section id="geometry">
<div class="ts-label">02 / Channel dimensions</div>
<h2>Where the flow splits and rejoins</h2>
<figure>
<a href="/assets/projects/pinched-flow/channels.svg"><img src="/assets/projects/pinched-flow/channels.svg" alt="Dimensioned top view of the 75 by 25 mm chip. Two 1 mm arms join on the centerline. The divider starts 8 mm after the pinch and ends 2 mm before the outlets." width="1200" height="594" loading="lazy"></a>
<figcaption>Plan view · Teal marks the channels in the cast device. The upper path narrows to 1.10 mm before widening to 6.00 mm. All channels are 0.20 mm deep.</figcaption>
</figure>
<h3>Entering the upper path</h3>
<p>The first expansion widens from 0.40 to 15 mm over 8 mm. Multiplying the bead radius by the width ratio of 37.5 gives a first estimate of the bead center’s distance from the upper wall. The largest bead’s outer edge falls about 2.89 mm from the wall, leaving 0.31 mm inside the 3.20 mm entrance.</p>
<div class="ts-results">
<table>
<thead><tr><th scope="col">Bead diameter</th><th scope="col">Estimated center after first expansion</th><th scope="col">Target outlet</th></tr></thead>
<tbody>
<tr><td>53–63 µm</td><td>0.99–1.18 mm from upper wall</td><td>Top</td></tr>
<tr><td>125–150 µm</td><td>2.34–2.81 mm from upper wall</td><td>Middle</td></tr>
</tbody>
</table>
</div>
<h3>Collecting three streams</h3>
<p>The divider ends 2 mm before the outlet split. That short gap lets the two paths share the same upstream and downstream pressures while keeping the second expansion close to the collectors. Rounded tips and gradual tapers reduce abrupt corners where air can collect.</p>
<p>The first outlet tip sits 2.55 mm below the upper wall, dividing the two bead collectors within the expanded upper stream. The second sits at the chip centerline, leaving the lower half for buffer. Three withdrawal pumps set how much flow enters each outlet, so the final collection boundaries depend on the pump settings as well as the tip positions.</p>
</section>
<section id="model">
<div class="ts-label">03 / Mold geometry</div>
<h2>From the raised pattern to the chip</h2>
<iframe title="Rotate and inspect the microfluidic mold" src="/assets/projects/pinched-flow/viewer.html" width="900" height="510" style="height:510px" loading="lazy"></iframe>
<p class="ts-space">The 25 × 75 mm cavity matches the glass slide. A 5 mm minimum margin around the channel network leaves space for bonding. Each 1 mm diameter post extends 1 mm above the rim so the cast has open ports.</p>
</section>
<section id="fabrication">
<div class="ts-label">04 / Fabrication</div>
<h2>Resin mold and glass bonding</h2>
<div class="ts-grid">
<div>
<h3>Print the mold</h3>
<p>Orient the flat cavity floor parallel to the resin vat in PreForm. At the Form 4’s 50 µm pixel pitch, the pinch spans eight pixels. With 25 µm layers, the relief is eight layers high.</p>
<h3>Wash and cure</h3>
<p>Wash for five minutes on the build plate and five more off the plate. Drain the inverted mold for 30 minutes and check for an even sheen. Surface cure for 60 seconds at room temperature with supports attached, then remove them.</p>
<h3>Cast and seal</h3>
<p>Mix the PDMS base and curing agent at 10:1 by mass. Degas, cast, cure and peel the chip from the mold. Plasma treat the channel face and glass slide, then align and bond the two surfaces.</p>
</div>
<figure>
<a href="/assets/projects/pinched-flow/plasma.jpg"><img src="/assets/projects/pinched-flow/plasma.jpg" alt="A PDMS device and glass slide inside a glowing plasma chamber" width="1120" height="1493" loading="lazy"></a>
<figcaption>Plasma treatment before bonding · CHBE 4200 course photograph.</figcaption>
</figure>
</div>
</section>
<section id="scale">
<div class="ts-label">05 / Design limits</div>
<h2>What sets the particle size range?</h2>
<p>A 150 µm bead has just 50 µm of total vertical clearance in the nominal channel. Resin printing can resolve the shallow relief in a few layers, while filament extrusion would leave bead lines on the surface that transfers to the glass seal. The flatness of that surface matters as much as the width of the pinch.</p>
<p>Larger beads would need a deeper channel and a wider entrance to the upper path. Widening the pinch also brings the two bands closer together, so a wider expansion or a second sorting stage could recover some of that spacing. For higher throughput, several identical chips could run in parallel with balanced flow rates.</p>
<p>At the small end, wall roughness and variations in focusing can blur the difference between nearby bead sizes. Once the spread within each band approaches the distance between the bands, changing the outlet positions alone cannot separate them cleanly.</p>
</section>
</div>
