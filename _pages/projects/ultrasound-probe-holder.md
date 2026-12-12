---
title: "Ultrasound Probe Holder"
layout: single
permalink: /projects/ultrasound-probe-holder/
classes: wide
excerpt: "Two one-piece cradles fit different ultrasound probes close to an ER nurse’s palm."
header:
  teaser: /assets/projects/ultrasound-probe-holder/holders.jpg
---

<p class="project-back"><a href="{{ '/portfolio/' | relative_url }}">← Back to portfolio</a></p>

<div class="project-hero">
  <img src="{{ '/assets/projects/ultrasound-probe-holder/holders.jpg' | relative_url }}" alt="CAD rendering of the wide teal holder and the longer, narrower blue holder, each with four pairs of strap slots" width="1680" height="1260" style="height:auto" fetchpriority="high">
  <div>
    <p class="portfolio-kicker">CHBE 4200 · Digital Fabrication</p>
    <h2>Keeping the probe close to the palm</h2>
    <p>Ellie uses two ultrasound probes. Each has its own printed cradle, with the same forearm fit and strap layout.</p>
    <ul class="portfolio-tags"><li>Hybrid Modeling</li><li>Autodesk Fusion</li><li>3D Printing</li></ul>
  </div>
</div>

<nav class="portfolio-nav" aria-label="Project sections">
  <a href="#fit">Fit</a><a href="#models">3D models</a><a href="#design">Design</a><a href="#testing">Testing</a><a href="#materials">Materials</a>
</nav>

## Working with Ellie’s wrist motion {#fit}

Ellie, an emergency room nurse, uses tape to hold an ultrasound probe against her hand. The probe gradually shifts as she works, especially when she presses down. She also pointed out how the tape looks to a patient. She wanted a holder that looked like it belonged with the rest of her equipment.

Ellie has good wrist mobility, so I wanted her to be able to aim the scanning face by moving her wrist. I started with the position of that face and worked back toward her forearm. Keeping the grip close to her palm meant I could leave the scanning end exposed without putting a bracket between the probe and the patient.

## Two probes, two cradles {#models}

<iframe title="Interactive CAD models of the large and small ultrasound probe holders" src="{{ '/assets/projects/ultrasound-probe-holder/viewer.html' | relative_url }}" width="900" height="520" style="display:block;width:100%;height:520px;border:1px solid #c8dbd7;border-radius:.5rem;background:#f5f8f7" loading="lazy"></iframe>

The smaller probe actually needed the longer holder. Its narrow grip extends farther toward the cable, so shrinking the large cradle would have put the end wall in the way. I kept the forearm section the same and gave the smaller grip another 10 mm of length.

## Building the fit in Fusion {#design}

I used a hybrid workflow in Autodesk Fusion. I grounded the scan of Ellie’s hand and forearm and brought in the two probe models. With each probe in its scanning position, I took cross sections along the arm and grip. At the forearm, the inside of the shell follows the scan. Near the palm, the rim drops and the channel curves toward the probe. I lofted through the sections to make that transition continuous.

I modeled two types of straps in the assembly. For the forearm band, the slot edges set the endpoints and the arm scan set the height of the arch between them. For the probe band, the grip profile determined the arch. Even on the same probe, the grip changes shape between the two strap locations. I took a separate section at each location and lofted between the two edges of each band. Width parameters let me adjust the 22 mm forearm bands and 19 mm probe bands independently.

An earlier version connected the cuff and cradle with a diagonal rib. That left very little of the part resting on the print bed. I replaced the rib with a continuous flat base that runs the length of the holder. Each shell prints in one piece and needs no screws. The opening at the tip leaves the scanning face clear.

## Checking the fit and retention {#testing}

The first interference check caught a high spot where the rim passed under the palm. I lowered that edge and opened up the cable end of the smaller cradle. In the revised assembly, the closest distance between the hand scan and either shell was about 2.1 mm.

| Minimum distance in Fusion | Large probe | Small probe |
|:---|---:|---:|
| Hand to probe | 8.67 mm | 9.38 mm |
| Cradle to probe | 0.32 mm | 0.60 mm |

I moved each seated probe 5 mm forward and then 5 mm back from its starting position. In both directions the probe intersected the cradle wall. When I lifted each probe straight up, it cleared the walls at 2, 8 and 20 mm. That difference explains why I kept two straps across the grip. The curved seat limits sliding along the holder, while the straps hold both ends down.

The question for the plaster hand is how much each probe moves under pressure. I would mark the grip at the rim, press on the scanning face and check whether the mark shifts or one end lifts. The fixed cradle also ties the probe angle to the forearm. If that makes it difficult to follow the curve of an arm, I would try a short pivot near the scanning face and repeat the same test.

## Skin contact and cleaning {#materials}

I would use smooth, removable silicone bands against the forearm and keep the hook-and-loop closures on the probe side, away from the skin. The slots and the textured closures are the first places I would check for trapped gel. I would also round and smooth the printed edges that come close to the wrist.

Before choosing a final material for the shell, I would compare printed samples and silicone strips using the germicidal wipes Ellie uses at work. I would follow the wipe’s contact time and check for cracking, tackiness and changes in strap tension after repeated cleaning. I would also verify the material supplier’s skin contact guidance for the finished part.
