---
title: "Ultrasound Probe Holder"
layout: single
permalink: /projects/ultrasound-probe-holder/
classes: wide
excerpt: "I printed two ultrasound probe holders for Ellie, an ER nurse. Each fits a different probe and uses the same forearm cuff."
header:
  teaser: /assets/projects/ultrasound-probe-holder/printed-pair.jpg
---

<p class="project-back"><a href="{{ '/portfolio/' | relative_url }}">← Back to portfolio</a></p>

<div class="project-hero">
  <a href="{{ '/assets/projects/ultrasound-probe-holder/printed-pair.jpg' | relative_url }}">
    <img src="{{ '/assets/projects/ultrasound-probe-holder/printed-pair.jpg' | relative_url }}" alt="Two white printed holders with different gray probe shapes strapped into the cradles and black liners inside the cuffs" width="3024" height="4032" style="display:block;height:auto;max-height:none;aspect-ratio:1;object-fit:cover" fetchpriority="high">
  </a>
  <div>
    <p class="portfolio-kicker">CHBE 4200 · Digital Fabrication</p>
    <h2>Keeping the probe close to the palm</h2>
    <p>I printed a separate cradle for each of Ellie’s two ultrasound probes. Both use the same lined cuff and adjustable forearm bands.</p>
    <ul class="portfolio-tags"><li>Hybrid Modeling</li><li>Autodesk Fusion</li><li>3D Printing</li></ul>
  </div>
</div>

<nav class="portfolio-nav" aria-label="Project sections">
  <a href="#fit">Fitting</a><a href="#models">3D models</a><a href="#design">Design</a><a href="#testing">Testing</a><a href="#materials">Materials</a>
</nav>

## Fitting the holder with Ellie {#fit}

Ellie, an emergency room nurse, used tape to hold an ultrasound probe against her hand. The probe would gradually shift as she worked, especially when she pressed down. She also wanted something that looked like it belonged with the rest of her equipment when she walked into a patient’s room.

<figure class="project-media">
  <a href="{{ '/assets/projects/ultrasound-probe-holder/fitting.jpg' | relative_url }}" style="display:block;width:100%">
    <img src="{{ '/assets/projects/ultrasound-probe-holder/fitting.jpg' | relative_url }}" alt="Ellie wearing the white holder with two gray bands around her forearm and two black straps securing the probe beside her palm" width="4032" height="3024" style="display:block;height:auto;aspect-ratio:2.1;object-fit:cover;object-position:50% 38%;margin-bottom:0" decoding="async">
  </a>
  <figcaption>Ellie trying on the printed holder. The gray bands adjust the cuff independently of the black straps around the probe.</figcaption>
</figure>

When Ellie tried on the holder, the grip sat alongside her palm and the scanning end extended beyond her hand. The curve in the white shell brought the grip in close while leaving room for her hand beside it. I could see one detail I had missed in CAD. The free ends of the gray bands stood up above her forearm. I would add a sliding loop to each band to tuck those ends flat.

## Two probes, two cradles {#models}

<iframe title="Interactive CAD models of the large and small ultrasound probe holders" src="{{ '/assets/projects/ultrasound-probe-holder/viewer.html' | relative_url }}" width="900" height="520" style="display:block;width:100%;height:520px;border:1px solid #c8dbd7;border-radius:.5rem;background:#f5f8f7" loading="lazy"></iframe>

The smaller probe needed the longer holder. Its narrow grip extends farther toward the cable, so shrinking the large cradle would have put the end wall in the way. I kept the forearm section the same and gave the smaller grip another 10 mm of length.

## Building the fit in Fusion {#design}

I used a hybrid workflow in Autodesk Fusion. I grounded the scan of Ellie’s hand and forearm and brought in the two probe models. With each probe in its scanning position, I took cross sections along the arm and grip. At the forearm, the inside of the shell follows the scan. Near the palm, the rim drops and the channel curves toward the probe. I lofted through the sections to make that transition continuous.

I modeled two types of straps in the assembly. For the forearm band, the slot edges set the endpoints and the arm scan set the height of the arch between them. For the probe band, the grip profile determined the arch. Even on the same probe, the grip changes shape between the two strap locations. I took a separate section at each location and lofted between the two edges of each band. Width parameters let me adjust the 22 mm forearm bands and 19 mm probe bands independently.

An earlier version connected the cuff and cradle with a diagonal rib. That left very little of the part resting on the print bed. I replaced the rib with a continuous flat base that runs the length of the holder. Each shell prints in one piece and needs no screws. The opening at the tip leaves the scanning face clear.

## Checking clearance and grip {#testing}

The first interference check caught a high spot where the rim passed under the palm. I lowered that edge and opened up the cable end of the smaller cradle. In the revised assembly, the closest distance between the hand scan and either shell was about 2.1 mm.

| Minimum distance in Fusion | Large probe | Small probe |
|:---|---:|---:|
| Hand to probe | 8.67 mm | 9.38 mm |
| Cradle to probe | 0.32 mm | 0.60 mm |

In Fusion, I moved each probe 5 mm forward from its seated position, then tested a 5 mm shift in the opposite direction. Both shifts put the probe through the cradle wall. Lifting the probe straight up by 2, 8 or 20 mm produced no interference. That difference explains the two black straps on each print. The contoured seat resists sliding along the holder, and the straps keep the grip from lifting out at either end.

My next test would measure movement under pressure. With each holder mounted on the plaster hand, I would mark the grip at the rim, press on the scanning face and measure any shift in the mark. I would also check whether the opposite end lifts. Ellie has good wrist mobility, but the fixed cradle ties the probe angle to her forearm. If that makes it difficult to follow the curve of a patient’s arm, I would try a short pivot near the scanning face and repeat the same test.

## Skin contact and cleaning {#materials}

I lined the inside of both printed cuffs so the forearm rests against the liner. The hook-and-loop straps sit on the probe side, away from the skin. For the next version, I would use a removable silicone liner with a smooth surface. That would let me lift it out to clean the cuff and inspect the edges, strap slots and textured closures for trapped gel.

Before choosing a final material for the shell, I would test printed samples, the liner and the bands with the germicidal wipes Ellie uses at work. I would follow the contact time on the label and check for cracking, tackiness and changes in strap tension after repeated cleaning. I would also verify the supplier’s skin contact guidance for the finished liner and bands.
