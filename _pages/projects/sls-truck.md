---
title: "Generative Longboard Truck"
layout: single
permalink: /projects/sls-truck/
classes: wide
excerpt: "A longboard hanger and motor mount designed as one part, from metal optimization to a nylon fit check."
header:
  teaser: /assets/projects/sls-truck/assy.jpg
---
<link rel="stylesheet" href="/assets/projects/sls-truck/project.css">
<div class="truck-study" markdown="0">
<div class="ts-top"><a href="/portfolio/">← Portfolio</a><span class="ts-label">CHBE 4200 · GitHub Project 04</span></div>
<figure>
<a href="/assets/projects/sls-truck/assembly.jpg"><img src="/assets/projects/sls-truck/assembly.jpg" alt="Underside of a longboard with two aluminum hangers, orange wheels, inboard motors, belts and a central battery enclosure" width="2040" height="1080" fetchpriority="high"></a>
<figcaption>Longboard assembly render · Both trucks use the AlSi10Mg iteration 14 geometry. The lattice deck, battery and surrounding hardware are illustrative.</figcaption>
</figure>
<header><p>I combined the wheel hanger and motor mount into one part. The lightest aluminum design missed the safety target. Adding 12 g back gave me a 150 g hanger with a minimum safety factor of 2.252.</p></header>
<nav aria-label="Truck project sections"><a href="#outcomes">Models &amp; results</a><a href="#loads">Forces</a><a href="#prototype">Nylon prototype</a><a href="#discussion">Discussion</a></nav>
<section id="outcomes">
<div class="ts-label">01 / Generative design</div>
<h2>Two materials, one set of mounting points</h2>
<p>I minimized mass in Autodesk Fusion with a minimum safety factor of 2.0 and unrestricted manufacturing. I preserved the bearing seats, pivot and motor mounting features. The wheels, motor, pulleys and belt defined space that the structure had to leave clear.</p>
<div class="ts-grid">
<figure>
<h3>AlSi10Mg · 14</h3>
<img src="/assets/projects/sls-truck/al.jpg" alt="Fusion view of AlSi10Mg iteration 14" width="1100" height="800">
<figcaption>Aluminum · Selected for prototyping</figcaption>
</figure>
<figure>
<h3>17-4 PH · 16</h3>
<img src="/assets/projects/sls-truck/steel.jpg" alt="Fusion view of 17-4 PH iteration 16" width="1100" height="800">
<figcaption>Stainless steel · Converged outcome</figcaption>
</figure>
</div>
<div class="ts-results" tabindex="0" role="region" aria-label="Fusion outcome comparison">
<table class="ts-num">
<thead><tr><th>Material / iteration</th><th>Mass<br>(g)</th><th>Volume<br>(mm³)</th><th>Peak von Mises<br>stress (MPa)</th><th>Min. safety<br>factor</th><th>Max. displacement<br>(mm)</th></tr></thead>
<tbody>
<tr class="ts-choice"><th scope="row">AlSi10Mg · 14</th><td>150</td><td>56,262</td><td>106.566</td><td><strong>2.252</strong></td><td>1.293</td></tr>
<tr><th scope="row">AlSi10Mg · 15</th><td>138</td><td>51,792</td><td>142.116</td><td>1.689</td><td>2.513</td></tr>
<tr><th scope="row">17-4 PH · 16</th><td>391</td><td>50,091</td><td>159.336</td><td>3.766</td><td>1.050</td></tr>
</tbody></table>
</div>
<p>The highlighted row is the aluminum iteration I used as the starting point for the print. The results describe the original metal geometries under the modeled loads. The modified nylon part is for assembly checks only.</p>
</section>
<section id="loads">
<div class="ts-label">02 / Study setup</div>
<h2>Forces and motor torque</h2>
<p>I fixed the pivot and bushing support regions, leaving the axle ends and motor plate free to move. I applied all five loads together in one static case. Directions follow the Fusion model axes.</p>
<div class="ts-results" tabindex="0" role="region" aria-label="Applied loads">
<table><thead><tr><th>Load</th><th>Magnitude and direction</th><th>Application point</th><th>Rationale</th></tr></thead>
<tbody>
<tr><th scope="row">Rider weight</th><td>200 N per face, −Z</td><td>Both cylindrical axle bearing seats</td><td>An 800 N rider load shared evenly by four wheels.</td></tr>
<tr><th scope="row">Motor torque</th><td>8 N·m about −X</td><td>Slotted motor plate face around the shaft</td><td>Reaction to the specified torque of the Flipsky 6374 motor.</td></tr>
<tr><th scope="row">Lateral force</th><td>60 N per face, +X</td><td>Both axle end faces</td><td>Side force during a carve, estimated at 30% of the static wheel load.</td></tr>
<tr><th scope="row">Braking force</th><td>100 N per face, −Y</td><td>Both cylindrical axle bearing seats</td><td>Longitudinal force during braking, estimated at half the wheel load.</td></tr>
<tr><th scope="row">Road impact</th><td>400 N, −Z</td><td>One cylindrical axle bearing seat</td><td>An extra load on one wheel as it crosses a pavement seam.</td></tr>
</tbody></table>
</div></section>
<section id="prototype">
<div class="ts-label">03 / Assembly and pSLS</div>
<h2>Getting past the kingpin</h2>
<div class="ts-grid">
<figure><img src="/assets/projects/sls-truck/assy.jpg" alt="Fusion assembly showing belt routing between the motor and wheel pulley" loading="lazy"><figcaption>Fusion assembly · The seated belt cleared each metal hanger by 9.00 mm in CAD.</figcaption></figure>
<figure><img src="/assets/projects/sls-truck/nylon.jpg" alt="Print copy of the aluminum hanger with a revised kingpin opening" loading="lazy"><figcaption>Nylon print geometry · I extended the noncircular opening with a local Ø16 mm relief and cut my name into the part.</figcaption></figure>
</div>
<p class="ts-space">I checked the installation path by rotating the print copy around the seated pivot. The modeled kingpin gap went from 1.396 mm at 15° to 0.382 mm at 28.5°, then increased to 0.537 mm at 29.5°. These are samples along the insertion path. Steering travel, tool access and belt motion still need a physical check.</p>
<h3>Printed part and motion checks</h3>
{% assign truck_files = site.static_files | map: 'path' %}
<div class="ts-grid">
<figure>
{% if truck_files contains '/assets/projects/sls-truck/hanger.jpg' %}
<img src="/assets/projects/sls-truck/hanger.jpg" alt="Nylon pSLS part before installation" loading="lazy">
{% else %}
<div class="ts-empty">Photo pending</div>
{% endif %}
<figcaption><strong>01 · Hanger</strong> · Nylon pSLS part before installation</figcaption>
</figure>
<figure>
{% if truck_files contains '/assets/projects/sls-truck/mounted.jpg' %}
<img src="/assets/projects/sls-truck/mounted.jpg" alt="Truck mounted to the longboard deck" loading="lazy">
{% else %}
<div class="ts-empty">Photo pending</div>
{% endif %}
<figcaption><strong>02 · Installation</strong> · Truck mounted to the longboard deck</figcaption>
</figure>
<figure>
{% if truck_files contains '/assets/projects/sls-truck/turning.gif' %}
<img src="/assets/projects/sls-truck/turning.gif" alt="Pivot clearance as the mounted truck turns" loading="lazy">
{% else %}
<div class="ts-empty">Motion study pending</div>
{% endif %}
<figcaption><strong>03 · Steering</strong> · Pivot clearance as the mounted truck turns</figcaption>
</figure>
<figure>
{% if truck_files contains '/assets/projects/sls-truck/drivetrain.gif' %}
<img src="/assets/projects/sls-truck/drivetrain.gif" alt="Motor pulley, belt and wheel turning together on the deck" loading="lazy">
{% else %}
<div class="ts-empty">Motion study pending</div>
{% endif %}
<figcaption><strong>04 · Belt drive</strong> · Motor pulley, belt and wheel turning together on the deck</figcaption>
</figure>
</div>
</section>
<section id="discussion" class="ts-copy">
<div class="ts-label">04 / Discussion</div>
<h2>Designing for motion and assembly</h2>
<h3>Why put the motor mount on the hanger?</h3>
<p>When I turn a longboard, the hanger pivots relative to the deck. The motor needs to follow the wheel through that motion or the belt can lose alignment. A separate clamp can keep the motor on the hanger, but it adds a joint that can slip. I wanted to see how much material it would take to connect the motor directly to the same structure that carries the wheels.</p>
<p>I kept the bearing seats, pivot interface, motor slots and shaft opening in their original positions. That left Fusion free to change the material between them. The most interesting difference between the two sides of the truck is where the motor arm joins the axle. The ribs on that side have to carry a twisting load back to the center while leaving room for the belt.</p>
<h3>A similar problem at the wheel of a hypercar</h3>
<p>The <a href="https://digitaldesignnetwork.org/news/modern-uses-of-generative-design/">Czinger 21C BrakeNode</a> combines the brake caliper and suspension upright. The Digital Design Network describes how Divergent used generative design to consolidate eight pieces into one. <a href="https://www.asme.org/topics-resources/content/3d-printing-meets-high-performance-in-czinger-hypercars">ASME’s account</a> also describes how the structure routes brake fluid. Both the BrakeNode and the hanger have to keep two systems accurately positioned relative to the same wheel.</p>
<p>That is where powder bed fusion makes a difference. With a milling cutter, I would need a path into the narrow space between the axle ribs and the motor arm. A laser can build those ribs a layer at a time. <a href="https://www.roadandtrack.com/car-culture/a42396407/the-real-value-of-3d-printing/">Divergent’s manufacturing team</a> describes using laser powder bed fusion for its metal parts. A production version of my hanger would still need a build orientation that allows support removal, access for finishing the bearing seats and a way to inspect the thin branches.</p>
<h3>How I chose the loads</h3>
<p>I started at the wheels. A 200 N load at each wheel corresponds to about 82 kg distributed evenly across four wheels. During a turn, the contact patches also push sideways. I used 60 N per side, or 30% of the vertical load, to represent a moderate carve. Braking changes the direction of the force on the bearings, so I included a longitudinal force equal to half the vertical load.</p>
<p>A pavement seam can hit one wheel before the other. The 400 N impact on one axle end makes the hanger bend asymmetrically. It also illustrates a limitation of my setup. Because the forces act together, the affected side sees 600 N vertically when the rider load is included. That is a static approximation of a short event. The 8 N·m motor reaction comes from the specified Flipsky 6374 torque.</p>
<p>I would separate acceleration, braking, left and right turns, and single-wheel impacts in another study. I would measure vertical acceleration over a known bump and belt tension under power to refine the inputs. Replacing the fixed supports with compliant bushings would also help show how much of the predicted stiffness comes from the mounting assumptions.</p>
<h3>What the extra 12 grams bought</h3>
<p>The lightest aluminum result was tempting at 138 g, but its minimum safety factor was 1.689. Going back one iteration added 12 g and brought that value to 2.252. The maximum displacement also fell from 2.513 to 1.293 mm. That change mattered more to me than reaching the last iteration.</p>
<p>The stainless steel design occupied about 11% less volume than the selected aluminum design, yet weighed 241 g more. Its higher strength allowed it to reach a safety factor of 3.766 even with a higher peak stress. Steel reduced the maximum displacement by 0.243 mm. I chose the aluminum geometry for the nylon prototype because it met the study target with substantially less mass.</p>
<h3>The check that changed the print</h3>
<p>The first issue I found during assembly was invisible in the seated position. With the pivot in its cup, the edge of the opening caught the kingpin as the hanger rotated into place. I enlarged the relief on the print copy and repeated the rotation at several angles. The smallest gap I measured was 0.382 mm at 28.5°. That is the first place I will check on the physical part.</p>
<p>Both hangers interfered with the kingpin at ten degrees during installation. I kept those designs intact so the stresses correspond to the geometry Fusion evaluated. The nylon copy lets me test the opening before committing to metal.</p>
<p>I would use generative design again for a low-volume bracket with several fixed interfaces. It gave me useful alternatives quickly, but it could only avoid the space I told it to reserve. A damaged motor arm would also mean replacing the entire hanger. For a board that needs frequent repairs, that tradeoff could justify keeping a removable mount.</p>
</section>
<p><a href="/portfolio/">← Back to portfolio</a></p>
</div>
