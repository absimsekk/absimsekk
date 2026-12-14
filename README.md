<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/banner-dark@2x.png">
  <img src="media/banner-light.png" alt="3-D booster render, in-cylinder CFD velocity, check-valve gap jet and finned-housing temperature field" width="100%">
</picture>

## Berkay Şimşek

CFD - Digital twin engineer from METU. (BSc METU 2023, MSc METU 2026). 
### My MSc. Thesis on high-pressure reciprocating compressor (Project diagram)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/pipeline-dark.svg">
  <img src="media/pipeline-light.svg" alt="Project pipeline: valve flow tests and valve CFD give the valve model; steady housing tests (value), transient cool-down tests (validity of one constant coefficient) and housing CFD give the wall heat-transfer condition; both feed the 0-D model and the 3-D cylinder CFD, which cross-check each other and are validated on the test rig; the 0-D model, ported to Python, runs the booster simulator" width="100%">
</picture>

### Projects

**Compressor work**

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-compressor-cfd-dark.png"><img src="media/cards/thumb-compressor-cfd.png" alt="Temperature in the two-stage compressor: cylinders, check-valve bodies and interstage pipe" width="100%"></picture>
<p><a href="https://github.com/astralisxx/reciprocating-compressor-cfd"><b>Reciprocating compressor CFD</b></a><br>
Transient 3-D CFD of the whole two-stage nitrogen booster to 690 bar in OpenFOAM, compared with its digital twin; grew out of my MSc thesis CFD in ANSYS Fluent.</p>
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-twin-vs-cfd-dark.png"><img src="media/cards/thumb-twin-vs-cfd.png" alt="Streamlines through the two-stage booster while gas moves between the stages, with the stage-1 gas temperature of the digital twin and the CFD" width="100%"></picture>
<p><a href="https://github.com/astralisxx/booster-twin-vs-cfd"><b>Digital twin vs CFD</b></a><br>
The two-stage booster computed twice, by its 0-D digital twin and by the 3-D CFD: temperature, pressure and gas flow over one crank revolution, compared zone by zone.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-check-valve-dark.png"><img src="media/cards/thumb-check-valve.png" alt="Velocity in the gap of a ball check valve" width="100%"></picture>
<p><a href="https://github.com/astralisxx/check-valve-cfd"><b>High-pressure check valves</b></a><br>
Steady 3-D CFD and flow experiments of the compressor's ball check valves, matched to infer lift and effective flow area.</p>
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-heat-transfer-dark.png"><img src="media/cards/thumb-heat-transfer.png" alt="Temperature field of a finned compressor housing" width="100%"></picture>
<p><a href="https://github.com/astralisxx/compressor-heat-transfer"><b>Compressor heat transfer</b></a><br>
Cool-down experiments and conjugate CFD of the finned housings give the wall heat-transfer condition for the 0-D and 3-D models.</p>
</td>
</tr>
</table>

**Software**

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/astralisxx/logos-yb690-booster"><img src="media/cards/thumb-booster.jpg" alt="3-D cutaway of the two-stage booster in the simulator" width="100%"></a>
<p><a href="https://github.com/astralisxx/logos-yb690-booster"><b>LOGOS-YB690 Booster</b></a><br>
Desktop simulator and inverse-design tool for a two-stage reciprocating gas booster. Real-gas physics core in Python/SciPy, tested against the MATLAB reference models; FastAPI, Tauri, three.js.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/astralisxx/the-factory-showcase"><img src="media/cards/thumb-factory.png" alt="A room on The Factory's isometric ship" width="100%"></a>
<p><a href="https://github.com/astralisxx/the-factory-showcase"><b>The Factory</b></a><br>
Desktop app that runs command-line coding agents as a robot crew on an isometric ship: missions as pipelines, approval gates, Keep/Undo, and a benchmark harness.</p>
</td>
</tr>
</table>

**My other CFD Projects**

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-woven-screen-dark.png"><img src="media/cards/thumb-woven-screen.png" alt="Velocity streamlines weaving through the wires of a woven screen in the flow channel, coloured by velocity magnitude" width="100%"></picture>
<p><a href="https://github.com/astralisxx/woven-screen-cfd"><b>Woven wire screen</b></a><br>
Resolved 3-D CFD in OpenFOAM of flow and a fast surface reaction on a fine woven screen, checked against pressure-drop and mass-transfer correlations.</p>
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-gliding-arc-dark.png"><img src="media/cards/thumb-gliding-arc.png" alt="Jet and recirculation cells between the electrode plates of a gliding-arc reactor" width="100%"></picture>
<p><a href="https://github.com/astralisxx/gliding-arc-cfd"><b>Gliding-arc reactor</b></a><br>
Cold-flow 3-D CFD in OpenFOAM of a planar gliding-arc plasma reactor: how much gas bypasses the electrodes, with particle-tracking residence times.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="media/cards/thumb-impinging-jet-dark.png"><img src="media/cards/thumb-impinging-jet.png" alt="Helium jet pressing a dimple into a dish of water, with the gas and water speed and the circulation cells in the water" width="100%"></picture>
<p><a href="https://github.com/astralisxx/impinging-jet-cfd"><b>Helium jet on water</b></a><br>
Sharp-interface, deforming-mesh CFD in OpenFOAM of a laminar helium jet pressing a dimple into water, run to 15 s and checked against a COMSOL reference model.</p>
</td>
<td width="50%" valign="top">
</td>
</tr>
</table>

The source code of these projects is private.

### Research

- **Conference paper.** A. B. Şimşek, B. Erdoğan, N. B. Üner, "Computational Design of a High-Pressure
  Compressor and Its Experimental Validation", ICCHMT 2025, Lecture Notes in Mechanical Engineering,
  Springer, pp. 390-399, 2026. https://doi.org/10.1007/978-3-032-16138-3_36
- **Conference paper.** F. Turgut, A. B. Şimşek, N. B. Üner, B. Erdoğan, "Analysis of a High-Pressure
  Reciprocating Compressor Piston's 2D Simulation Utilizing Computational Fluid Dynamics", ICBASET 2024,
  The Eurasia Proceedings of Science, Technology, Engineering and Mathematics, vol. 28, pp. 352-359, 2024.
  https://doi.org/10.55549/epstem.1523562
- **MSc thesis.** "Experimental and Numerical Design of a High-Pressure Reciprocating Compressor",
  METU Chemical Engineering, 2026. Supervisor Asst. Prof. Dr. Necip Berker Üner; co-supervisor
  Dr. Barış Erdoğan (Logos Kimya).
- **Journal manuscript** on the compressor model and its validation: in preparation.

### Tools

**CFD:** ANSYS Fluent and Meshing (dynamic mesh, UDFs in C, k-omega SST, real-gas equations of state)<br>
**Modelling:** MATLAB (stiff ODE systems), Python (NumPy, SciPy, Cantera)<br>
**Software:** FastAPI, Tauri, JavaScript, three.js, Plotly, pytest, Playwright, GitHub Actions<br>
**Experiments:** high-pressure compressor test rig, in-cylinder pressure and mass-flow measurement

### Contact

[Google Scholar](https://scholar.google.com/citations?user=OxW7kAoAAAAJ) · Ankara, Türkiye
