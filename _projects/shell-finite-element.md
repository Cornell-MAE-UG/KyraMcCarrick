---
layout: project
title: "Flat Shell Finite Element for Bicycle Tubes"
description: Coding a flat shell element in Python to analyze thin-walled tubes
image: /assets/images/shell-element/tube-load-cases.png
---

<style>
  .pi { margin: 10px 0 30px; }
  .pi-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .pi-tags span { font-size: 0.8em; padding: 3px 10px; border-radius: 999px; background: #e6e8ef; color: #3a3f58; }
  .se-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 16px; margin: 10px 0 40px; }
  .se-stat { background: #fff; border-radius: 8px; padding: 16px; box-shadow: 0 4px 8px rgba(0,0,0,0.08); text-align: center; }
  .se-stat b { display: block; font-family: 'Merriweather', serif; font-size: 1.7em; color: #3a3f58; line-height: 1.2; }
  .se-stat small { color: #666; font-size: 0.85em; }
  .se-fig { margin: 18px 0 34px; text-align: center; }
  .se-fig img { width: 100%; max-width: 820px; height: auto; border-radius: 8px; background: #fff; box-shadow: 0 4px 8px rgba(0,0,0,0.08); }
  .se-fig figcaption { font-size: 0.88em; color: #555; margin-top: 8px; }
  .se-table { overflow-x: auto; margin: 18px 0 10px; }
  .se-table table { width: 100%; border-collapse: collapse; background: #fff; font-size: 0.92em; border-radius: 8px; overflow: hidden; box-shadow: 0 4px 8px rgba(0,0,0,0.06); }
  .se-table th, .se-table td { padding: 9px 14px; border-bottom: 1px solid #eee; text-align: right; }
  .se-table th:first-child, .se-table td:first-child { text-align: left; }
  .se-table th { background: #f0f1f5; }
  .se-note { font-size: 0.85em; color: #666; margin-bottom: 34px; }
  .se-eq { overflow-x: auto; margin: 6px 0 18px; }
  .se-fig.diagram img { max-width: 620px; box-shadow: none; border: 1px solid #e6e8ef; }
</style>
 
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
 
<div class="pi">
  <p><em>MAE 4700 · Cornell University · Fall 2026</em><br>
  Team: Kyra McCarrick, Elise Boisson</p>
  <div class="pi-tags">
    <span>Python</span><span>NumPy / SciPy</span><span>Finite Element Method</span><span>Plate &amp; Shell Theory</span><span>ANSYS (SHELL181)</span><span>Code Verification</span>
  </div>
</div>
 
---
 
<div class="se-stats">
  <div class="se-stat"><b>0.7%</b><small>max stress difference from ANSYS</small></div>
  <div class="se-stat"><b>37%</b><small>clamp stress peak missed by beam theory</small></div>
  <div class="se-stat"><b>~1,500</b><small>lines of solver code</small></div>
</div>
 
### Overview
 
Bicycle frames are usually analyzed by treating each tube as a beam. That works for stresses away from the ends, but it can't capture what happens in the tube wall itself: local bending where the tube is held at a joint, the cross-section going oval, and the stress concentrations these cause. Predicting them requires modeling the wall as a shell, a surface that both stretches and bends.
 
Commercial codes like ANSYS have shell elements, but their formulations are hidden from the user. We originally planned to iterate on a frame design in ANSYS, but changed course to build our own shell element from first principles so we'd understand, and could check, what a commercial element computes. We then used it on a 32 × 1 mm steel bike tube and cross-checked every result against ANSYS on the same mesh.
 
### The Element
 
Each four-node element combines three parts:
 
- **Reissner–Mindlin plate (bending):** we chose Mindlin over classical Kirchhoff plate theory because it only needs simple, continuous shape functions, which work on the general quadrilateral meshes a tube frame needs.
- **Plane-stress membrane (stretching):** carries most of the load in a tube under axial force, torsion, and bending.
- **Drilling rotation:** a Hughes–Brezzi penalty that stabilizes the rotation about each element's normal without resisting rigid-body motion.
 
The elements are flat facets assembled into 3D through a local-to-global coordinate transformation. A standard bilinear plate element "locks" (becomes far too stiff) as the wall gets thin, so we used selective reduced integration, sampling the shear stiffness only at the element center.
 
### Formulation
 
**Kinematics and strains.** Normals to the mid-surface stay straight but can rotate independently of it, so the in-plane displacements vary linearly through the thickness. The bending curvatures and transverse shear strains then depend only on first derivatives:
 
<div class="se-eq">
\[
u_x = z\,\theta_y,\qquad u_y = -z\,\theta_x,\qquad
\boldsymbol{\kappa} = \nabla_s \boldsymbol{\phi},\qquad
\boldsymbol{\gamma} = \nabla u_z + \boldsymbol{\phi},\qquad
\boldsymbol{\phi} = \begin{bmatrix}\theta_y \\ -\theta_x\end{bmatrix}
\]
</div>
 
**Stress resultants.** Integrating the stresses through the thickness gives bending moments and shear forces per unit length, with the shear correction factor 5/6:
 
<div class="se-eq">
\[
\mathbf{M} = \mathbf{D}_b\,\boldsymbol{\kappa},\quad
\mathbf{D}_b = \frac{E t^3}{12(1-\nu^2)}\begin{bmatrix}1 & \nu & 0\\ \nu & 1 & 0\\ 0 & 0 & \tfrac{1-\nu}{2}\end{bmatrix},
\qquad
\mathbf{Q} = \mathbf{D}_s\,\boldsymbol{\gamma},\quad
\mathbf{D}_s = \tfrac{5}{6}\,G t\,\mathbf{I}
\]
</div>
 
<figure class="se-fig diagram">
  <a href="{{ '/assets/images/shell-element/stress-resultants.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/stress-resultants.png' | relative_url }}" alt="Sign convention for the shear forces and bending and twisting moments on a plate element"></a>
  <figcaption>Sign convention for the resultants on the +x and +y faces (thickness exaggerated). Double arrows are moment vectors by the right-hand rule; positive M<sub>xx</sub> and M<sub>yy</sub> put the top face in tension.</figcaption>
</figure>
 
The top and bottom face stresses then follow from the moments, the plate version of σ = Mc/I:
 
<div class="se-eq">
\[
\boldsymbol{\sigma}_{\text{top/bot}} = \pm \frac{6\,\mathbf{M}}{t^2}
\]
</div>
 
**Weak form.** Only first derivatives appear, so standard bilinear (Q4) shape functions are enough:
 
<div class="se-eq">
\[
\int_{\Omega} (\nabla_s \mathbf{w}_\phi)^T \mathbf{D}_b\, (\nabla_s \boldsymbol{\phi})\, d\Omega
+ \int_{\Omega} (\nabla w + \mathbf{w}_\phi)^T \mathbf{D}_s\, (\nabla u_z + \boldsymbol{\phi})\, d\Omega
= \int_{\Omega} w\, q\, d\Omega + \text{boundary terms}
\]
</div>
 
**Shear locking and selective integration.** In pure bending, a bilinear element produces a spurious shear strain whose energy grows with the square of element size over thickness, so a thin wall refuses to bend:
 
<div class="se-eq">
\[
\frac{U_s}{U_b} = \frac{5}{12}(1-\nu)\left(\frac{h}{t}\right)^2
\]
</div>
 
That spurious strain is zero at the element center, so we integrate bending with the 2×2 Gauss rule and shear with a single point:
 
<div class="se-eq">
\[
\mathbf{K}_b = \sum_{g=1}^{4} \mathbf{B}_b^T \mathbf{D}_b \mathbf{B}_b \det\mathbf{J}\,\Big|_{(\pm 1/\sqrt{3},\,\pm 1/\sqrt{3})},
\qquad
\mathbf{K}_s = 4\,\mathbf{B}_s^T \mathbf{D}_s \mathbf{B}_s \det\mathbf{J}\,\Big|_{(0,\,0)}
\]
</div>
 
<figure class="se-fig diagram">
  <a href="{{ '/assets/images/shell-element/plate-element-dofs.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/plate-element-dofs.png' | relative_url }}" alt="Plate element nodal degrees of freedom and integration points"></a>
  <figcaption>The plate element: (a) each node carries a deflection and two rotations (double arrows are rotation vectors), matching the ANSYS degrees of freedom UZ, ROTX, ROTY; (b) bending is integrated at four points; (c) shear only at the center.</figcaption>
</figure>
 
**Shell assembly.** Each flat element adds membrane and drilling stiffness to the plate, in its own local frame. The drilling penalty ties the rotation about the normal to the in-plane spin of the material, so it doesn't resist rigid-body rotation:
 
<div class="se-eq">
\[
\mathbf{K}' = \mathbf{K}_m + \mathbf{K}_b + \mathbf{K}_s + \mathbf{K}_\theta,
\qquad
\Pi_d = \frac{1}{2}\int_{\Omega} \alpha G t \left(\theta'_z - \omega_z\right)^2 d\Omega
\]
</div>
 
Each element gets its own local frame at its centroid. The normal comes from the cross product of the diagonals, which averages out slight warping, and the first in-plane axis follows edge 1 → 2, matching ANSYS:
 
<div class="se-eq">
\[
\mathbf{e}_3 = \frac{\mathbf{d}_{13} \times \mathbf{d}_{24}}{\lVert \mathbf{d}_{13} \times \mathbf{d}_{24} \rVert},
\qquad
\mathbf{e}_1 = \frac{\mathbf{a} - (\mathbf{a}\cdot\mathbf{e}_3)\,\mathbf{e}_3}{\lVert \mathbf{a} - (\mathbf{a}\cdot\mathbf{e}_3)\,\mathbf{e}_3 \rVert},\quad \mathbf{a} = \mathbf{X}_2 - \mathbf{X}_1,
\qquad
\mathbf{e}_2 = \mathbf{e}_3 \times \mathbf{e}_1
\]
</div>
 
<figure class="se-fig diagram">
  <a href="{{ '/assets/images/shell-element/local-element-frame.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/local-element-frame.png' | relative_url }}" alt="Local coordinate frame of a shell element in a general 3D orientation"></a>
  <figcaption>Local frame of an element in a general orientation. e<sub>3</sub> comes from the diagonals (dashed), e<sub>1</sub> from edge 1 → 2.</figcaption>
</figure>
 
The local stiffness is rotated into global coordinates with this frame, applied to both the translations and the rotations of all four nodes:
 
<div class="se-eq">
\[
\mathbf{K}^e = \mathbf{T}^T \mathbf{K}' \,\mathbf{T},
\qquad
\mathbf{T} = \operatorname{diag}(\mathbf{R}, \mathbf{R}, \dots, \mathbf{R}) \quad (24 \times 24)
\]
</div>
 
### Code and Testing
 
The solver is written in Python with NumPy and SciPy in two layers: a standalone plate solver, and a shell solver that reuses the plate element unchanged and adds the 3D frame and transformation. We tested each function against a hand calculation or an exact property before building on it, and those unit checks remain in the code. Every solve checks stiffness symmetry, the residual, and global force and moment equilibrium before writing results, and the tube studies stop if any key result drifts more than 0.5% from its stored value.
 
We verified the element step by step: a cantilever strip against Timoshenko beam theory, simply supported and clamped plates against exact series solutions (with the error shrinking at the theoretical rate as the mesh is refined), and two standard shell benchmarks, the Scordelis–Lo roof and the pinched cylinder, reaching 99.3% and 99.8% of the published values.
 
<figure class="se-fig">
  <a href="{{ '/assets/images/shell-element/shear-locking.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/shear-locking.png' | relative_url }}" alt="Plate deflection versus slenderness for selective and full shear integration"></a>
  <figcaption>Shear locking: with full integration the element gets far too stiff as the plate thins. Our selective integration stays within 0.13% of the exact answer up to a span-to-thickness ratio of 1000.</figcaption>
</figure>
 
### Bicycle Tube Results
 
We modeled a 400 mm steel tube, clamped at one end as if welded to a stiff joint, under three separate loads: 1000 N axial, 10 N·m torsion, and 200 N bending. Our code and ANSYS SHELL181 solved the same 3,840-element mesh, and both were compared with tube and beam theory.
 
<figure class="se-fig">
  <a href="{{ '/assets/images/shell-element/tube-load-cases.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/tube-load-cases.png' | relative_url }}" alt="Three tube load cases: axial force, torsion, and bending"></a>
  <figcaption>The three load cases on the 32 × 1 mm tube, clamped at one end.</figcaption>
</figure>
 
<div class="se-table">
  <table>
    <thead><tr><th>Result</th><th>Theory</th><th>Our code</th><th>ANSYS</th></tr></thead>
    <tbody>
      <tr><td>Axial stress (MPa)</td><td>10.275</td><td>10.275</td><td>10.275</td></tr>
      <tr><td>Torsional shear stress (MPa)</td><td>6.644</td><td>6.638</td><td>6.636</td></tr>
      <tr><td>Bending stress, mid-length (MPa)</td><td>54.71</td><td>54.46</td><td>54.65</td></tr>
      <tr><td>Bending stress, near clamp (MPa)</td><td>100.7</td><td>111.4</td><td>112.0</td></tr>
      <tr><td>Tip displacement in bending (mm)</td><td>–</td><td>1.844</td><td>1.851</td></tr>
    </tbody>
  </table>
</div>
<p class="se-note">Theory is thin-walled tube theory for the 48-sided mesh, or beam theory at the outer surface for bending. Bending stresses are von Mises values on the tube wall.</p>
 
Away from the clamp, all three agree. Near it, both shell models read about 11% above beam theory, and the real peak is higher still. The clamp stops the wall from contracting radially the way it wants to under axial stress, so the wall bends locally. Thin-shell theory gives this bending a decay length of
 
<div class="se-eq">
\[
\frac{1}{\beta} = \frac{\sqrt{R t}}{\left[3(1-\nu^2)\right]^{1/4}} = 3.06\ \text{mm}
\]
</div>
 
and puts the peak 37% above the beam stress. A graded mesh with 0.25 mm elements at the clamp matched that theory to 0.3%, while a uniform 5 mm mesh, in both our code and ANSYS, missed the peak by 20–23%.
 
<figure class="se-fig">
  <a href="{{ '/assets/images/shell-element/clamp-boundary-layer.png' | relative_url }}"><img src="{{ '/assets/images/shell-element/clamp-boundary-layer.png' | relative_url }}" alt="Stress near the clamp: finite element results versus thin-shell theory"></a>
  <figcaption>Stress near the clamp on the graded mesh. Our results (dots) follow thin-shell theory, while beam theory (dashed) misses the peak.</figcaption>
</figure>
 
For frame design, this means a beam model misses the joint stress entirely, and a shell mesh has to be refined to about 1 mm near joints even when it gets every global quantity right.
 
### Limitations and Next Steps
 
The element can lock on distorted meshes, supports only quadrilaterals, and is linear and static, with no welds or residual stresses. The natural next step is a real tube junction, which would need triangular elements, an import routine for ANSYS meshes, and an assumed-strain element such as MITC4 that holds up on distorted meshes.
