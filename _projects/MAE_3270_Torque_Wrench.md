---
layout: project
title: MAE 3270 – Mechanics of Engineering Materials
description: Designing a horizontally indicating torque wrench
---

# Designing a Horizontally Indicating Torque Wrench

## Objective

Design a non-ratcheting, 3/8-inch horizontally indicating torque wrench rated for a maximum torque of **600 in·lbf**.

## Design Constraints

- Yield safety factor: \(X_0 = 2\)
- Crack-growth safety factor: \(X_K = 2\)
- Fatigue stress safety factor: \(X_S = 1.5\)
- The wrench must sustain a fully reversed torque of T = 600textin·lbf for 10^5 cycles.
- Required deflection: 1in

# Baseline Design
**CAD of the wrench**
L = 16 for baseline, 20 for my design
h = 0.45
b = 0.5
Steel M42

## Comparing Baseline Hand Calculations vs. FEM
Analysis | Max Normal Stress (ksi)| Deflection (in)
---|---|--
Hand Calculation (MATLAB) | 35.56 | 0.421
FEM (Ansys) | 77.7 | 0.466

The FEM shows stress concentrations near the intersection of the drive and handle. This is because there are sharp corners there. That is why the maximum stress from FEM is much greater than the hand calculation. If I ignore stress concentrations, and just consider the handle, I can see that the max stress from the hand calculations mostly agree with FEM. The hand calculations predict a lower deflection than the FEM. This is due different boundary conditions. The hand calculations assume the whole end of the wrench's drive is fixed (beam bending assumption), while the FEM set the upper section of the drive fixed. This difference in boundary conditions allows the FEM simulation to deflect more, since the bottom of the drive isn't fixed, unlike the hand calculation assumption. 

# My Design

**CAD of my Design**

I used MATLAB calculations to help determine the appropriate material for the wrench. I used the following values to guide my material selection I used the Granta database to compare candidate materials and selected **titanium, metastable-beta alloy, Ti-3Al-8V-6Cr-4Zr-4Mo**.

### Material Property Comparison
Comparison|Young's Modulus (10^6 psi) | Yield Strength (ksi) | Possion's Ratio | Fracture Toughness (ksi*in^1/2)| Fatigue Strength (ksi) | Deflection, MATLAB (in) | 
---|---|---|---|---|--|--
Requirement | _ | > 35.56 | - | > 28.233 | > 53.33 | > 1
Baseline  | 32 | 370 | 0.29 | 15 | 150 | 0.421
Ti | 15.4 |  160 | 0.36 | 54.6 | 117 | 1.3682

**Boundary Conditions**

**Normal Stress of my design**

## Comparing Hand Calculations vs. FEM for my design
Analysis | Max Normal Stress (ksi)| Deflection (in)
---|---|--
Hand Calculation (MATLAB) | 35.56 | 1.3682
FEM (Ansys) | 77.7 | 1.2161

FEM predicted a lower deflection than my hand calculations because it doesn't consider my fillet. My fillet adds a little material, increasing the moment of inertia, which increases stiffness and therefore decreases the deflection just a little bit. Of course, the FEM shows stress concentrations so the max stress there is much greater, but when just looking at the handle, it mostly agrees with the beam bending assumption from my hand calculations.

This titanium material costs **12.9USD/lb** and has a density of **0.174lb/in^3**. It is recyclable, has a mass of approximately **0.834 lb**, so the estimated material cost of **$11.85 USD** for this device. It also has good machinability and is not susceptible to stress-corrosion cracking. Its low elastic modulus allowed me to pass my deflection requirement without creating a very long handle.

## FEM analysis

**Boundary Conditions**






## MATLAB Analysis

The following MATLAB script calculates the design constraints and estimates the wrench's deflection.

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
```


## Reflection

One factor I would consider when designing this wrench would how I am manufacturing this device, and how much it costs to machine this shape from the bulk material. I would also consider the carbon footprint of the transportation of the bulk material and machining it to its final form. Besides Google and AI, I would consult websites . Lifelong learning is essential for engineers because discoveries and innovations are constantly made, so we must adapt to keep up with the industry's pace. I envision myself talking with co-workers, reading papers or magazines, and keeping in touch with professors and experts to keep up with the innovations in engineering.

