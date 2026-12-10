---
layout: project
title: MAE 3270 – Mechanics of Engineering Materials
description: Designing a horizontally indicating torque wrench
image: ![line Ti](/fa25-portfolio-Tien/assets/wrench/Ti/stress_conc_ti.png)
---

# Designing a Horizontally Indicating Torque Wrench

## Objective

Design a non-ratcheting, 3/8-inch horizontally indicating torque wrench rated for a maximum torque of **600 in·lbf**.

## Design Constraints

- Yield safety factor: \(X_0 = 2\)
- Crack-growth safety factor: \(X_K = 2\)
- Fatigue stress safety factor: \(X_S = 1.5\)
- The wrench must sustain a fully reversed torque of T = 600in·lbf for 10^5 cycles.
- Required deflection: 1in

# Wrench Geometry for both Baseline and My Unique Design
![CAD](/fa25-portfolio-Tien/assets/wrench/CAD.jpeg)
Figure 1: CAD screenshot of my unique design. Baseline design has similar dimensions; differences are noted in the figure.

L = 16in for baseline, 20in for my design
h = 0.45in
b = 0.5in
0.05in radius fillets
Baseline Material: M42 Steel

**Boundary Conditions for FEM Baseline**
![BC Ti](/fa25-portfolio-Tien/assets/wrench/Baseline/bc_base.png)
Figure 2: Boundary Condition Diagram for FEM of Baseline design. The top part of the drive has 0 displacement, and the face at the end of the handle is loaded at 37.5lbf.

**Normal Stress of Baseline FEM**
![norm Ti](/fa25-portfolio-Tien/assets/wrench/Baseline/normal_stress_base.png)
Figure 3: FEM Normal Stress of Baseline Design

## Comparing Baseline Hand Calculations vs. FEM
<table>
  <thead>
    <tr>
      <th>Analysis</th>
      <th>Max Normal Stress (ksi)</th>
      <th>Deflection (in)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Hand Calculation (MATLAB)</td>
      <td>35.56</td>
      <td>0.421</td>
    </tr>
    <tr>
      <td>FEM (Ansys)</td>
      <td>94.825</td>
      <td>0.466</td>
    </tr>
  </tbody>
</table>
Table 1

note that the FEM shows stress concentrations from sharp corners, which wasn't considered in the hand calculations. Look at figure 5, the normal stress plot of a line along the handle; if I disregard the stress concentration, FEM says max normal stress is ~35ksi, which agrees with my hand calculation. 

**FEM deformation, baseline**
![def_Ti](/fa25-portfolio-Tien/assets/wrench/Baseline/deformation_base.png)
Figure 4: FEM deformation of baseline design

The FEM shows stress concentrations near the intersection of the drive and handle. This is because there are sharp corners there. That is why the maximum stress from FEM is much greater than the hand calculation. If I ignore stress concentrations, and just consider the handle, I can see that the max stress from the hand calculations mostly agree with FEM. The hand calculations predict a lower deflection than the FEM. This is due different boundary conditions. The hand calculations assume the whole end of the wrench's drive is fixed (beam bending assumption), while the FEM set the upper section of the drive fixed. This difference in boundary conditions allows the FEM simulation to deflect more, since the bottom of the drive isn't fixed, unlike the hand calculation assumption. 

**Normal Stress along the handle, baseline**
![line base](/fa25-portfolio-Tien/assets/wrench/Baseline/line_stress_base.png)
Figure 5: Normal stress along the handle. When disregarding the drive, maximum normal stress along the handle is similar to beam bending assumption from hand calculations (~34-36ksi). I ignore the 40ksi peak because that comes from the stress concentration of the sharp corners.

**Close up at drive-handle stress concentrations, baseline**
![line base](/fa25-portfolio-Tien/assets/wrench/Baseline/stress_conc_base.png)
Figure 6: Close up at stress concentrations near sharp corners where the driver and handle meet. 

# My Design

# Wrench Geometry for both Baseline and My Unique Design
![CAD](/fa25-portfolio-Tien/assets/wrench/CAD.jpeg)
Figure 7: CAD screenshot of my unique design. Baseline design has similar dimensions; differences are noted in the figure.

I used MATLAB calculations to help determine the appropriate material for the wrench. I used the following values to guide my material selection I used the Granta database to compare candidate materials and selected **titanium, metastable-beta alloy, Ti-3Al-8V-6Cr-4Zr-4Mo**.

<h3>Material Property Comparison</h3>

<table>
  <thead>
    <tr>
      <th>Comparison</th>
      <th>Young's Modulus (10<sup>6</sup> psi)</th>
      <th>Yield Strength (ksi)</th>
      <th>Poisson's Ratio</th>
      <th>Fracture Toughness (ksi·in<sup>1/2</sup>)</th>
      <th>Fatigue Strength (ksi)</th>
      <th>Deflection, MATLAB (in)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Requirement</td>
      <td>—</td>
      <td>&gt; 35.56</td>
      <td>—</td>
      <td>&gt; 28.233</td>
      <td>&gt; 53.33</td>
      <td>&gt; 1</td>
    </tr>
    <tr>
      <td>Baseline</td>
      <td>32</td>
      <td>370</td>
      <td>0.29</td>
      <td>15</td>
      <td>150</td>
      <td>0.421</td>
    </tr>
    <tr>
      <td>Ti</td>
      <td>15.4</td>
      <td>160</td>
      <td>0.36</td>
      <td>54.6</td>
      <td>117</td>
      <td>1.3682</td>
    </tr>
  </tbody>
</table>
Table 2

Factor of safeties for baseline:
```matlab
X0_baseline = 10.4062
XK_baseline = 1.0626
XS_baseline = 4.2188
```

Factors of safeties for my design:
```matlab
X0_ti = 4.5000
XK_ti = 3.8678
XS_ti = 3.2906
```
When checking back with the factor of safety constraints, I can see that my design passes easily, compared to the baseline design. 

**Boundary Conditions for FEM My design**
![BC Ti](/fa25-portfolio-Tien/assets/wrench/Ti/bc_ti.png)
Figure 8. The top part of the drive has 0 displacement, and the face at the end of the handle is loaded at 30lbf.

**Normal Stress of my design**
![norm Ti](/fa25-portfolio-Tien/assets/wrench/Ti/normal_stress_ti.png)
Figure 9

**FEM deformation, my design**
![def_Ti](/fa25-portfolio-Tien/assets/wrench/Ti/deformation_ti.png)
Figure 10

## Comparing Hand Calculations vs. FEM for my design
<table>
  <thead>
    <tr>
      <th>Analysis</th>
      <th>Max Normal Stress (ksi)</th>
      <th>Deflection (in)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Hand Calculation (MATLAB)</td>
      <td>35.56</td>
      <td>1.3682</td>
    </tr>
    <tr>
      <td>FEM (Ansys)</td>
      <td>77.7</td>
      <td>1.2161</td>
    </tr>
  </tbody>
</table>
Table 3

FEM predicted a lower deflection than my hand calculations because it doesn't consider my fillet. My fillet adds a little material, increasing the moment of inertia, which increases stiffness and therefore decreases the deflection just a little bit. Of course, the FEM shows stress concentrations so the max stress there is much greater, but when just looking at the handle, it mostly agrees with the beam bending assumption from my hand calculations. If you look at the normal stress on a line along the handle in figure 11, the max stress is ~36ksi, which is close the to 35.56ksi prediction from the hand calculations.

**Normal Stress along the handle, my design**
![line Ti](/fa25-portfolio-Tien/assets/wrench/Ti/line_stress_ti.png)
Figure 11: When disregarding the drive, you can see the maximum normal stress along the handle is similar to the beam bending assumption from hand calculations (~36ksi).

**Close up at drive-handle stress concentrations, my design**
![line Ti](/fa25-portfolio-Tien/assets/wrench/Ti/stress_conc_ti.png)
Figure 12: Close up of stress concentrations near fillets of my unique design.

This titanium material costs **12.9USD/lb** and has a density of **0.174lb/in^3**. It is recyclable, has a mass of approximately **0.834 lb**, so the estimated material cost of **$11.85 USD** for this device. It also has good machinability and is not susceptible to stress-corrosion cracking. Its low elastic modulus allowed me to pass my deflection requirement without creating a very long handle.

![CAD_Base](/fa25-portfolio-Tien/assets/wrench/Ti_props.png)
Figure 13: Granta Screenshot of my unique material choice for the torque wrench.

## MATLAB Analysis

The following MATLAB script calculates the design constraints, estimates the wrench's deflection, and checks the factor of safety of the wrench based on  material properties and geometry.

```matlab
% all in (in)
% ductile analysis since metal
% Material Name: Stainless steel, martensitic, ASTM CA-6NM, cast, tempered
% I also like Titanium, metastable-beta alloy, Ti-3AI-8V-6Cr-4Zr-4Mo
M = 600; % in-lbf max torque
L = 20;
h = 0.45;
b = 0.5;
a = 0.04; % in
E = 15.4e6; % psi I'm using max E to ensure I meet deflection requirement
nu = 0.36;

% Constraints
X0 = 2; 
XK = 2; % assumed crack depth 0.04 in 1mm
XS = 1.5;

% Yield Constraint
I = (b*h^3)/12;
max_stress = M*h/(2*I);
s0 = X0*max_stress % psi, this is a minimum
P = M/L

% Fracture Constraint
KIC = XK*1.12*sqrt(pi*a)*max_stress % psi*in^1/2 minimum

% Fatigue Constraint
sa = XS*max_stress % ksi, for 10^5 cycles

% Solving for deflection
x_P = M*L^2/(3*E*I)

% Back calculate to make sure material passes factor of safeties.
s0_baseline = 370e3; % psi
sa_baseline = 150e3; % psi
KIC_baseline = 15e3; % psi*in^1/2

s0_ti = 160e3; % psi
sa_ti = 117e3; % psi
KIC_ti = 54.6e3; % psi*in^1/2

X0_baseline = s0_baseline/max_stress
XK_baseline = KIC_baseline/(1.12*sqrt(pi*a)*max_stress)
XS_baseline = sa_baseline/max_stress

X0_ti = s0_ti/max_stress
XK_ti = KIC_ti/(1.12*sqrt(pi*a)*max_stress)
XS_ti = sa_ti/max_stress
```


## Reflection

One factor I would consider when designing this wrench would be how I am manufacturing this device, and how much it costs to machine this shape from the bulk material. For example, am I using additive or subtractive manufacturing? How hard is it to lathe this material? I would also consider the carbon footprint of the transportation of the bulk material and machining it to its final form. Besides Google and AI, I would consult websites or resources such as ASTM or ISO to read standard manufacturing, experimental testing, and other industry standards. Lifelong learning is essential for engineers because discoveries and innovations are constantly made, so we must adapt to keep up with the industry's pace. I envision myself talking with co-workers, reading papers or magazines, and keeping in touch with professors and experts to keep up with the innovations in engineering.

