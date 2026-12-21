---
layout: project
title: "Pressure Vessel Thermal Management (M.Eng.)"
description: "Heat Transfer Modeling and Testing of the VDSSV"
technologies:
  - MATLAB
  - ANSYS Fluent
  - Thermocouple DAQ
image: /assets/images/VDSSV-Cover.jpg
---
<br><br><br><br><br><br><br>

<details open>
<summary><strong>Overview</strong></summary>

<br>

<p>The Variable Density and Speed of Sound Vessel (VDSSV) in Cornell's Bewley Applied Turbulence Lab is a sealed pressure vessel with a ducted fan that produces a jet for turbulence research. Filled with a gas such as sulfur hexafluoride, it reaches high Mach numbers at relatively low flow speeds.</p>
<p>The catch is heat. The fan draws up to 2.4 kW, and because the vessel is sealed, the gas keeps warming until experiments have to stop and wait for it to cool. For this M.Eng. project, Marco Xerri and I worked to identify what limits heat rejection and to evaluate modifications that would allow longer runs, with a target steady-state temperature no more than 5 °C above room temperature.</p>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Setup.jpg' | relative_url }}"
       alt="The VDSSV in the lab"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 1: The VDSSV
  </figcaption>
</figure>

</details>

<hr>

<details>
<summary><strong>Thermal Resistance Model</strong></summary>

<br>

<p>Heat has to convect from the gas to the inner wall, conduct through the steel, and convect from the outer surface to the room. I built the base MATLAB model, which treats each step as a thermal resistance:</p>
$$ R_{conv} = \frac{1}{hA} $$

<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Thermal-Network-Full.png' | relative_url }}"
       alt="Full thermal resistance circuit with parallel steel wall and extension branches joined by the bolted-joint contact resistance"
       style="width:100%; height:auto;">
  <figcaption style="font-size:0.85em; color:#555; margin-top:4px;">Network with an extension: the steel wall and extension branches are in parallel, linked through the bolted joint.</figcaption>
</figure>

<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Thermal-Network.png' | relative_url }}"
       alt="Thermal resistance circuit for the base case: 2400 W heat source, gas node, fin, steel wall and outer-air resistances to room temperature"
       style="width:100%; height:auto;">
  <figcaption style="font-size:0.85em; color:#555; margin-top:4px;">Sample circuit for the base case. Values are from the untuned model at 2400 W, so they differ from the tuned results below.</figcaption>
</figure>

<p>The network includes the internal fins and bolted-joint contact resistance. Initial inner heat transfer coefficients came from jet impingement and internal duct flow correlations. A lumped-capacitance transient model predicted two very different time scales: seconds for the gas and hours for the steel wall.</p>

</details>

<hr>

<details>
<summary><strong>ANSYS Fluent Simulation</strong></summary>

<br>

<p>I simulated the steady-state problem in ANSYS Fluent using the SST k-omega turbulence model, a momentum-driven jet zone, and a heat source matching the 2.4 kW fan power. A three-mesh convergence study (about 0.24 to 1.0 million cells) showed gas temperatures changing by less than 0.2% on the final refinement.</p>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-ANSYS-Temperature.png' | relative_url }}"
       alt="ANSYS temperature distribution"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 2: Temperature Distribution
  </figcaption>
</figure>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-ANSYS-Metal.png' | relative_url }}"
       alt="ANSYS metal temperature"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 3: Metal Temperature, Including Internal Fins
  </figcaption>
</figure>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-ANSYS-Streamlines.png' | relative_url }}"
       alt="ANSYS streamlines"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 4: Streamlines Inside and Outside the Vessel
  </figcaption>
</figure>
<p>The downstream end runs hotter and its fin is nearly saturated, while a low-velocity recirculation region toward the upstream end reduces heat transfer over roughly half of the wall.</p>

</details>

<hr>

<details>
<summary><strong>Experimental Testing</strong></summary>

<br>

<p>We ran unpressurized air tests with Type K thermocouples on both sides of the steel wall, in the gas, and on a fin, at upstream and downstream locations.</p>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Thermocouples.png' | relative_url }}"
       alt="Thermocouple locations"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 5: Approximate Thermocouple Locations (dimensions in mm)
  </figcaption>
</figure>
<p>Our first run at full power (80 A) ended after about two minutes when a connection at the speed controller failed. The 10 AWG supply wire is typically rated for about 30 A, so we repeated the test at 21.5 A (645 W) and recorded nearly two hours of data.</p>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Long-Run.png' | relative_url }}"
       alt="Temperature history of the 645 W run"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 6: Raw Temperature History, 645 W Run
  </figcaption>
</figure>
<p>The gas responded with a time constant of about 30 seconds and the steel with one of about 2.5 hours. Since the run was shorter than one wall time constant, we extrapolated to steady state with exponential fits and estimated the uncertainty with a Monte Carlo analysis.</p>

</details>

<hr>

<details>
<summary><strong>Model Tuning and Comparison</strong></summary>

<br>

<p>I tuned the MATLAB model's heat transfer coefficients and effective wall conductivity to match the measured resistances, and separately to match the ANSYS results.</p>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Extrapolation.png' | relative_url }}"
       alt="Tuned model compared with measurements"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 7: Measured Inner Gas Temperature, Extrapolation, and Tuned Model
  </figcaption>
</figure>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Resistances.png' | relative_url }}"
       alt="Comparison of thermal resistances"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 8: Thermal Resistances Across Models and Experiment
  </figcaption>
</figure>
<p>The models disagree noticeably on individual resistances, but the tuned models and experiment agree that <strong>outer convection is the bottleneck</strong>. The fitted wall conductivity (0.61 W/m·K) is far below that of steel, so we treat it as an effective value that also absorbs contact resistance, paint, and measurement error.</p>

</details>

<hr>

<details>
<summary><strong>Proposed Solutions</strong></summary>

<br>

<p>We used the experiment-tuned model to predict each modification at the full 2,400 W. Heat transfer coefficients are held at their tuned values, apart from the added fan or heat pump. Room temperature is 294.25 K.</p>
<table style="width:95%; border-collapse:collapse; text-align:center; margin-bottom:1rem;">
  <tr>
    <th style="border:1px solid black; padding:6px;">Modification</th>
    <th style="border:1px solid black; padding:6px;">Predicted gas temperature</th>
    <th style="border:1px solid black; padding:6px;">Rise above room</th>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">Current vessel</td>
    <td style="border:1px solid black; padding:6px;">about 334 K</td>
    <td style="border:1px solid black; padding:6px;">about 40 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">Double the internal fins</td>
    <td style="border:1px solid black; padding:6px;">about 334 K</td>
    <td style="border:1px solid black; padding:6px;">about 40 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">Aluminum patch behind the jet</td>
    <td style="border:1px solid black; padding:6px;">about 334 K</td>
    <td style="border:1px solid black; padding:6px;">about 40 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">0.9 m aluminum extension</td>
    <td style="border:1px solid black; padding:6px;">about 321 K</td>
    <td style="border:1px solid black; padding:6px;">about 27 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">0.9 m steel extension</td>
    <td style="border:1px solid black; padding:6px;">about 321 K</td>
    <td style="border:1px solid black; padding:6px;">about 27 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">External fan (outer h doubled)</td>
    <td style="border:1px solid black; padding:6px;">about 321 K</td>
    <td style="border:1px solid black; padding:6px;">about 26 K</td>
  </tr>
  <tr>
    <td style="border:1px solid black; padding:6px;">Heat pump over 0.9 m steel extension</td>
    <td style="border:1px solid black; padding:6px;">about 302 K</td>
    <td style="border:1px solid black; padding:6px;">about 8 K</td>
  </tr>
</table>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-External-Fan.png' | relative_url }}"
       alt="Temperature versus outer convection coefficient"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 9: External Fan: Temperature vs. Outer Convection Coefficient
  </figcaption>
</figure>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Heat-Pump.png' | relative_url }}"
       alt="Heat pump extension results"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 10: Heat Pump: Temperature vs. Enclosed Extension Length
  </figcaption>
</figure>
<figure style="text-align:center; margin: 2rem 0;">
  <img src="{{ '/assets/images/VDSSV-Solutions.png' | relative_url }}"
       alt="Transient response of proposed solutions"
       style="width:125%; max-width:600px; display:block; margin:auto;">
  <figcaption style="font-size:0.9em; color:#555;">
    Figure 11: Predicted Gas Temperature Over 24 Hours (the direct-injection patch case is not physical)
  </figcaption>
</figure>

</details>

<hr>

<details>
<summary><strong>Conclusions</strong></summary>

<br>

<p>No single modeled change reached the 5 °C target at full power, but the heat pump over a steel extension came closest. We recommended:</p>
<ul>
  <li>Installing the steel extension first, since the lab already has the pieces</li>
  <li>Designing a heat pump enclosure to lower the temperature the extension rejects heat to</li>
  <li>Adding an external fan as a quick way to increase outer convection</li>
</ul>
<p>Next steps are upgrading the wiring, validating the model at 2,400 W, reducing thermocouple uncertainty, and retuning for sub-atmospheric SF6.</p>

</details>

<hr>

<details>
<summary><strong>Contributions</strong></summary>

<br>

<p>This was a two-person M.Eng. project with Marco Xerri. I developed the base MATLAB models, ran the ANSYS simulations, tuned the models, and helped with the thermocouple network used in the experiments. Marco developed MATLAB models and CAD, and helped with the experimental setup and data processing.</p>
<p>We thank Professor Gregory Bewley for his guidance and funding, Nicholas Schneider and Willie Henry for help running the tests, and Gebran Kastoun and Joseph Wang for help with the wiring and speed controller.</p>

</details>
