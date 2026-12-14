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
  <p><em>MAE 4272 · Cornell University · Fall 2026</em><br>
  Team: Kyra McCarrick, Ethan Kim, Kat Volkova, Erik Salamanca</p>
  <div class="wt-tags">
    <span>MATLAB</span><span>Blade Element Momentum theory</span><span>XFOIL</span>
    <span>CAD</span><span>SLA printing (Accura 25)</span><span>LabVIEW</span><span>Wind tunnel testing</span>
  </div>
</div>
 
---
 
<div class="wt-stats">
  <div class="wt-stat"><b>1.57 W</b><small>peak shaft power at 5.6 m/s</small></div>
  <div class="wt-stat"><b>2.4×</b><small>the power of the reference blade</small></div>
  <div class="wt-stat"><b>17</b><small>safety factor in a 10 m/s gust</small></div>
  <div class="wt-stat"><b>2379 RPM</b><small>max free spin (3000 RPM limit)</small></div>
</div>
 
### Project Overview
 
We were asked to design a three-bladed rotor for a small horizontal-axis wind turbine that extracts as much shaft power as possible in a wind tunnel and beats the course's reference blade (Lab 4 Blade 7). Each blade had to be at most 6 in long, overhang less than 2 in downstream, fit the existing hub, survive a 10 m/s gust in Accura 25 resin, and keep the rotor under 3000 RPM. We designed for 5.35 m/s, the wind speed that contributes the most energy under the course's specified wind distribution.
 
### Design Process
 
We chose the NACA 4412 airfoil for its high lift-to-drag ratio at low Reynolds numbers. A MATLAB Blade Element Momentum script, using XFOIL airfoil data, set the chord and twist at 20 stations along the blade to hold each section near its best angle of attack (7°) at a design tip-speed ratio of 7. A beam model under a 10 m/s gust gave a peak bending stress of 3.2 MPa, a safety factor of 17. Our first print, the "Drag Machine," wouldn't spin even above 8 m/s, so we thinned the trailing edge to cut drag, steepened the root pitch to stop the root from stalling, and widened the chord for more lift and starting torque.
 
<figure class="wt-fig narrow">
  <a href="{{ '/assets/images/wind-turbine/design-sketch.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/design-sketch.png' | relative_url }}" alt="Hand sketch of velocity triangles at the hub and tip of the blade"></a>
  <figcaption>Velocity triangles at the hub and tip. The inflow angle is steep at the hub and shallow at the tip, so the blade twists hard along its span.</figcaption>
</figure>
 
<figure class="wt-fig narrow">
  <a href="{{ '/assets/images/wind-turbine/bending-stress.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/bending-stress.png' | relative_url }}" alt="Plot of out-of-plane bending stress versus radial position"></a>
  <figcaption>Bending stress along the blade in a 10 m/s gust, far below Accura 25's 55 MPa flexural strength.</figcaption>
</figure>
 
<figure class="wt-fig">
  <a href="{{ '/assets/images/wind-turbine/redesign.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/redesign.png' | relative_url }}" alt="Annotated comparison of the initial and final blade designs"></a>
  <figcaption>The three changes from the initial prototype to the final design.</figcaption>
</figure>
 
### Testing Summary
 
We tested the final rotor at four wind speeds from 3.9 to 5.6 m/s. At each speed we raised the magnetic brake current in steps from free spin to stall, logging torque, RPM, and Pitot-tube pressure at each step, and computed shaft power, power coefficient, and tip-speed ratio. The rotor reached 1.57 W at 5.6 m/s and 0.99 W at 5.1 m/s, 2.4× the reference blade. Peak efficiency came at a tip-speed ratio of about 4.3 instead of 7, and power at the design speed was about a third of our model's prediction, which we attribute to bearing friction, tip losses, and the wider chord. Our next iteration would design around a tip-speed ratio of 4.5 and build friction and tip losses into the model.
 
<div class="wt-grid">
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/power-curves.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/power-curves.png' | relative_url }}" alt="Shaft power versus rotation rate at four wind speeds"></a>
    <figcaption>Power vs. RPM at each wind speed.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/vs-blade-7.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/vs-blade-7.png' | relative_url }}" alt="Power curve of our blade compared with the Lab 4 Blade 7 reference"></a>
    <figcaption>Our blade vs. the reference blade: 0.99 W vs. 0.40 W.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/cp-vs-tsr.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/cp-vs-tsr.png' | relative_url }}" alt="Power coefficient versus tip speed ratio"></a>
    <figcaption>Efficiency peaked at a tip-speed ratio of about 4.3, below the design value of 7.</figcaption>
  </figure>
  <figure class="wt-fig">
    <a href="{{ '/assets/images/wind-turbine/power-vs-wind-speed.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/power-vs-wind-speed.png' | relative_url }}" alt="Shaft power versus wind speed at constant RPM compared with cubic scaling"></a>
    <figcaption>Power rose faster than ideal V³ scaling as the airfoil performed better at higher Reynolds numbers.</figcaption>
  </figure>
</div>
 
<figure class="wt-fig">
  <a href="{{ '/assets/images/wind-turbine/stall-behavior.png' | relative_url }}"><img src="{{ '/assets/images/wind-turbine/stall-behavior.png' | relative_url }}" alt="Power plateau and sudden stall at 5.1 m/s, and torque versus speed"></a>
  <figcaption>Power held flat between 1150 and 1450 RPM, then the whole blade stalled suddenly under heavy braking.</figcaption>
</figure>
 
### My Contribution
 
I worked on every stage of the project: the MATLAB BEM model, the blade CAD and bending-stress check, the redesign after the first prototype, running the wind tunnel tests and analyzing the data, and writing the final report and presentation.