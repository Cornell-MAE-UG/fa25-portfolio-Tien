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
- The wrench must sustain a fully reversed torque of \(T = \pm 600\ \text{in·lbf}\) for \(10^5\) cycles.
- Required deflection: \(> 1\ \text{in}\)

## Material Selection

I used MATLAB calculations to help determine the appropriate material for the wrench. I used the following values to guide my material selection

Max Normal Stress (ksi) | Fracture Toughness KIC (ksi*in^1/2)| Fatigue Strength at 10^5 cycles (ksi)
----|---|-------
35.56 | 28.233 | 53.33


I used the Granta database to compare candidate materials and selected **titanium, metastable-beta alloy, Ti-3Al-8V-6Cr-4Zr-4Mo**.



**CAD of the wrench**
L = 20
h = 0.45
b = 0.5
**Relevant material properties**

Comparison|Young's Modulus (10^6 psi) | Yield Strength (ksi) | Possion's Ratio | Fracture Toughness (ksi*in^1/2)| Fatigue Strength (ksi) | Deflection, MATLAB (in) | 
---|---|---|---|---|--|--
Requirement | _ | > 35.56 | - | > 28.233 | > 53.33 | > 1
Ti | 15.4 |  _ | 0.36 | _ | _ | 1.3682

This titanium material costs **12.9USD/lb** and has a density of **0.174lb/in^3**.

My material is recyclable, has a mass of approximately **0.834 lb**, so the estimated material cost of **$11.85 USD** for this device. It also has good machinability and is not susceptible to stress-corrosion cracking. Its low elastic modulus allowed me to pass my deflection requirement without creating a very long handle.

## FEM analysis

**Boundary Conditions**


Analysis | Max Normal Stress (ksi)| Deflection (in)
---|---|--
Hand Calculation (MATLAB) | 35.56 | 1.3682
FEM (Ansys) | 77.7 | 1.2161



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

## Key Equations

Second moment of area for a rectangular cross-section:

\[
I = \frac{bh^3}{12}
\]

Maximum bending stress:

\[
\sigma_{\max} = \frac{Mc}{I}
\]

Yield-strength requirement:

\[
S_y \geq X_0 \sigma_{\max}
\]

Fracture-toughness requirement:

\[
K_{IC} \geq X_K(1.12)\sqrt{\pi a}\,\sigma_{\max}
\]

Estimated cantilever deflection:

\[
\delta = \frac{ML^2}{3EI}
\]

## Reflection

One factor I would consider when designing this wrench would how I am manufacturing this device, and how much it costs to machine this shape from the bulk material. I would also consider the carbon footprint of the transportation of the bulk material and machining it to its final form. Besides Google and AI, I would consult websites . Lifelong learning is essential for engineers because discoveries and innovations are constantly made, so we must adapt to keep up with the industry's pace. I envision myself talking with co-workers, reading papers or magazines, and keeping in touch with professors and experts to keep up with the innovations in engineering.

