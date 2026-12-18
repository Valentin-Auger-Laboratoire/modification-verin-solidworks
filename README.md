# Modifying a hydraulic cylinder in SolidWorks: replacing half-bushings with a spherical plain bearing

## Context
Engineering science lab in **CPGE TSI** (preparatory classes, September 2024) on a sailing boat's **hydraulic autopilot**: the system that steers the rudder from a set heading, using a hydraulic pump and a cylinder.
Done **in a group of five**, each student handling one part of the subject. **My part (C) was the cylinder**: analysing the joint between the cylinder end and its support bearing, then modifying it in SolidWorks.

The starting parts (bearing housing, cap, cylinder end, spherical bearing) are **models supplied with the lab subject**. This repository only contains **my screenshots** of the work done on them, not the subject files.

## 1. Analysis of the existing design
Originally, the cylinder end rotates in its housing on **two half-bushings**, clamped by a cap and two bolts.

| Question | What I concluded |
|---|---|
| Why two half-bushings? | They spread the load, reduce friction, take up wear and can be replaced without dismantling the whole cylinder. |
| Locating the cap on the housing | By shoulders and centring, then held by the fixing bolts. |
| Materials and blanks | Steels for loaded parts, bronze or engineering plastic for friction surfaces; cast or forged blanks, then machined. |
| Boring cap and housing together | Guarantees perfect alignment of the two half-bores, but the two parts become **matched** (not interchangeable) and manufacturing cost rises. |
| Fixing the pump body to the cap | With bolts: simple, but prone to **loosening under vibration**. |
| No seal | Risk of fluid leaks, pressure loss and premature wear, hence a less accurate and less reliable autopilot. |

![Original model with the half-bushings](images/03-modele-origine-solidworks.jpg)

## 2. Modification: a spherical plain bearing instead of the half-bushings
The specification requires a **maintenance-free radial spherical plain bearing GE 30 FW-2RS** (max cylinder force 2,400 N, cylinder tilt up to ±15°, target life 130,000 h). Steps carried out in SolidWorks:

1. **Delete** the two half-bushings, the cap, the fixing bolts and all the assembly mates attached to them.
2. **Insert** the spherical bearing and the new cylinder end, then **mate** them to the housing (concentric, coincident), without worrying yet about the shape of the contact surfaces.
3. **Edit the revolve sketch of the cylinder end** to locate and retain the bearing's **inner ring**: new seat, shoulder and updated dimensions (for example, one dimension goes from 24 to 38 mm and the radius from 21.5 to 19.5 mm).
4. **Edit the bore sketch of the support housing** to locate and retain the bearing's **outer ring**.

| | |
|---|---|
| ![Bearing, end and housing assembly](images/04-assemblage-rotule-fond-palier.jpg) | ![Assembly, another view](images/05-assemblage-rotule-vue-2.jpg) |
| Spherical bearing and cylinder end mated to the housing | Another view of the assembly |
| ![Modified cylinder end sketch](images/06-esquisse-fond-de-verin-modifiee.jpg) | ![Inner ring in position](images/07-bague-interieure-rotule-en-position.jpg) |
| Modified cylinder end sketch (dimensions and relations) | Bearing inner ring in position on the cylinder end |
| ![Final assembly](images/08-assemblage-final-rotule-palier.jpg) | ![Modified housing bore](images/09-alesage-palier-modifie.jpg) |
| Final assembly: bearing in the housing, cap and bolts | Support housing bore reworked for the outer ring |

## Skills
- reading and critiquing an existing technical solution before modifying it;
- working in an **existing assembly**: cleanly deleting parts and their mates without breaking the rest;
- modifying a part **through its sketch** (dimensions and geometric relations) to fit a standard component;
- thinking about axial retention: each ring of the bearing must be located **and** held in position.

## Limitations
The modified SolidWorks files were not kept: only the screenshots taken during the lab remain. The bearing choice was not checked with a life calculation in this lab.
