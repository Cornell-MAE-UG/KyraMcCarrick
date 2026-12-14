---
layout: project
title: Wind Turbine Blade Design
description: Desigining a wind turbine blade for MAE 4272
image: assets/images/Turbine_Cover.png
---
 
<style>
  .wt-hero { margin: 10px 0 30px; }
  .wt-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .wt-tags span { font-size: 0.8em; padding: 3px 10px; border-radius: 999px; background: #e6e8ef; color: #3a3f58; }
  .wt-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 16px; margin: 10px 0 40px; }
  .wt-stat { background: #fff; border-radius: 8px; padding: 16px; box-shadow: 0 4px 8px rgba(0,0,0,0.08); text-align: center; }
  .wt-stat b { display: block; font-family: 'Merriweather', serif; font-size: 1.7em; color: #3a3f58; line-height: 1.2; }
  .wt-stat small { color: #666; font-size: 0.85em; }
  .wt-fig { margin: 18px 0 34px; text-align: center; }
  .wt-fig img { width: 100%; height: auto; border-radius: 8px; background: #fff; box-shadow: 0 4px 8px rgba(0,0,0,0.08); }
  .wt-fig figcaption { font-size: 0.88em; color: #555; margin-top: 8px; }
  .wt-fig.narrow img { max-width: 720px; }
  .wt-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; margin: 18px 0 34px; }
  .wt-grid .wt-fig { margin: 0; }
  @media (max-width: 700px) { .wt-grid { grid-template-columns: 1fr; } }
</style>
 
<div class="wt-hero">
  <div class="wt-hero-text">
    <p><em>MAE 4272 · Cornell University · Fall 2026</em><br>
    Team: Kyra McCarrick, Ethan Kim, Kat Volkova, Erik Salamanca</p>
    <p>We designed, 3D printed, and wind-tunnel tested a three-bladed rotor for a small horizontal-axis wind turbine. The goal was to get as much shaft power as possible out of a 6 in blade and beat the course's reference blade.</p>
    <div class="wt-tags">
      <span>MATLAB</span><span>Blade Element Momentum theory</span><span>XFOIL</span>
      <span>CAD</span><span>SLA printing (Accura 25)</span><span>LabVIEW</span><span>Wind tunnel testing</span>
    </div>
  </div>
</div>
 
<!-- Optional: add a line about your own role, e.g.
**My role:** ...
-->
 
---
 
<div class="wt-stats">
  <div class="wt-stat"><b>1.57 W</b><small>peak shaft power at 5.6 m/s</small></div>
  <div class="wt-stat"><b>2.4×</b><small>the power of the reference blade</small></div>
  <div class="wt-stat"><b>17</b><small>safety factor in a 10 m/s gust</small></div>
  <div class="wt-stat"><b>2379 RPM</b><small>max free spin (3000 RPM limit)</small></div>
</div>
 
## Design
 
**Constraints:** blade span ≤ 6 in, under 2 in of downstream overhang, a fit to the existing hub, and a speed under 3000 RPM.
 
We picked the NACA 4412 airfoil and wrote a MATLAB Blade Element Momentum script that set the chord and twist at 20 stations along the blade, keeping each section near its best angle of attack (7°) at a design tip-speed ratio of 7.
 
<figure class="wt-fig narrow">
  <a href="{{ '/assets/images/wind-turbine/design-sketch.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/design-sketch.png' | relative_url }}" alt="Hand sketch of velocity triangles at the hub and tip of the blade"></a>
  <figcaption>Credit to my groupmate Kat for this Sketch. Velocity triangles at the hub and tip. The inflow angle is steep near the hub and shallow at the tip, so the blade twists hard along its span.</figcaption>
</figure>
 
<figure class="wt-fig narrow">
  <a href="{{ '/assets/images/wind-turbine/bending-stress.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/bending-stress.png' | relative_url }}" alt="Plot of out-of-plane bending stress versus radial position"></a>
  <figcaption>Bending stress along the blade in a worst-case 10 m/s gust. The peak stays far below Accura 25's 55 MPa flexural strength.</figcaption>
</figure>
 
## From "Drag Machine" to Final Design
 
Our first prototype wouldn't spin, even in wind above 8 m/s. We made three changes:
 
1. **Thinner trailing edge** to cut wake drag
2. **Steeper root pitch** so the root stopped stalling and started adding torque
3. **Wider chord** for more lift and starting torque, with the taper kept at the tip
 
<figure class="wt-fig">
  <a href="{{ '/assets/images/wind-turbine/redesign.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/redesign.png' | relative_url }}" alt="Annotated comparison of the initial and final blade designs"></a>
</figure>
 
## Wind Tunnel Results
 
We tested at four wind speeds from 3.9 to 5.6 m/s, adding load with a magnetic brake and measuring torque and RPM at each step.
 
<div class="wt-grid">
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/power-curves.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/power-curves.png' | relative_url }}" alt="Shaft power versus rotation rate at four wind speeds"></a>
    <figcaption>Power vs. RPM. Peak power rose almost sixfold from the lowest to the highest wind speed.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/vs-blade-7.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/vs-blade-7.png' | relative_url }}" alt="Power curve of our blade compared with the Lab 4 Blade 7 reference"></a>
    <figcaption>Our blade vs. the reference (Lab 4 Blade 7): 0.99 W vs. 0.40 W. It still came out ahead at a lower wind speed.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/cp-vs-tsr.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/cp-vs-tsr.png' | relative_url }}" alt="Power coefficient versus tip speed ratio"></a>
    <figcaption>Efficiency peaked at a tip-speed ratio of about 4.3, well below our design value of 7.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/power-vs-wind-speed.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/power-vs-wind-speed.png' | relative_url }}" alt="Shaft power versus wind speed at constant RPM compared with cubic scaling"></a>
    <figcaption>Power climbed faster than the ideal V³ scaling, since the airfoil works better at higher Reynolds numbers.</figcaption>
  </figure>
</div>
 
<figure class="wt-fig">
  <a href="{{ '/assets/images/wind-turbine/stall-behavior.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/stall-behavior.png' | relative_url }}" alt="Power plateau and sudden stall at 5.1 m/s, and torque versus speed"></a>
  <figcaption>Something we didn't expect: power held flat between 1150 and 1450 RPM, then the whole blade stalled suddenly under heavy braking.</figcaption>
</figure>
 
## Takeaways
 
- **The redesign worked.** The three changes took the rotor from not spinning at all to 1.57 W, and the blades held up through every test.
- **The model was optimistic.** We measured about a third of the power our BEM model predicted at the design wind speed. Bearing friction, tip losses, and the wider chord pulled peak efficiency down to a tip-speed ratio of 4.3–4.8.
- **Next time:** design around a tip-speed ratio of about 4.5, try a low-Reynolds-number airfoil that stalls more gently (such as the SG6043), and build measured friction and tip losses into the model.