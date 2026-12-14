---
layout: project
title: Leaf Blower Dissection
description: Fluid mechanics analysis and reverse-engineering of an everyday device.
image: /assets/images/Leafblower.jpg
---

<style>
  .pi { margin: 10px 0 30px; }
  .pi-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .pi-tags span { font-size: 0.8em; padding: 3px 10px; border-radius: 999px; background: #e6e8ef; color: #3a3f58; }
</style>
 
<div class="pi">
  <p><em>MAE 3230 · Cornell University · Fall 2025</em><br>
  Team: Kyra McCarrick, Kat Volkova, Leah Staller, Olivia Tolliver</p>
  <div class="pi-tags">
    <span>Reverse Engineering</span><span>Video Editing</span><span>Conservation of Mass</span><span>Bernoulli Equation</span><span>Cordier Diagrams</span><span>Haaland Equation</span><span>Pump Scaling Relations</span>
  </div>
</div>
 
---

### Project Overview
As part of the MAE 3230 Fluid Mechanics course, our final project involved dissecting an everyday item that utilizes fluid mechanical devices and producing an explanatory video. My group chose to reverse-engineer a leaf blower, which consists of centrifugal pumps, internal piping, fluid containers, and a two-stroke engine. I loved having the opportunity to get my hands dirty (literally) to see how the concepts I learned in lecture could be utilized to make everyday tasks easier. 

<div style="clear: both; padding-top: 20px;"></div>


### Video Presentation
I was responsible for the video editing process to ensure our technical analysis was communicated clearly. You can view our final project video below:

<div style="text-align: center; margin: 30px 0;">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/11J76z5qH6c?si=dJjyL5HEkluPkiAo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);"></iframe>
</div>

### Centrifugal Pump Analysis
Beyond video production, my primary technical contribution was conducting the analysis of the leaf blower's centrifugal pump. We disassembled the unit to examine the internal impeller and volute casing to understand how it accelerates the air.

<div style="display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin: 30px 0;">
    <div style="width: 45%; min-width: 300px; text-align: center;">
        <img src="{{ '/assets/images/centrifugalpump.jpeg' | relative_url }}" alt="Centrifugal Pump Impeller and Volute Casing" style="width: 100%; border-radius: 6px; border: 1px solid #eee; box-shadow: 2px 2px 6px rgba(0,0,0,0.05);">
        <p style="font-size: 0.9em; color: #666; margin-top: 10px;"><em>The internal centrifugal pump without its outer casing.</em></p>
    </div>
    <div style="width: 45%; min-width: 300px; text-align: center;">
        <img src="{{ '/assets/images/math.jpeg' | relative_url }}" alt="Pump Analysis Calculations" style="width: 100%; border-radius: 6px; border: 1px solid #eee; box-shadow: 2px 2px 6px rgba(0,0,0,0.05);">
        <p style="font-size: 0.9em; color: #666; margin-top: 10px;"><em>Mathematical analysis and pump relation calculations.</em></p>
    </div>
</div>