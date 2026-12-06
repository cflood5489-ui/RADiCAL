<img width="1430" height="865" alt="image" src="https://github.com/user-attachments/assets/28b9748e-d7c2-4204-9443-454dcabaf2d8" />




**Module**

29 LYSO plates × 1.5 mm and 28 W plates × 2.5 mm, alternating, LYSO first and last
Plate size: 14 × 14 mm
Tyvek: 0.2 mm per sheet, 2 sheets between each LYSO/W pair, 56 in total
Layer pitch (LYSO to next LYSO): 4.4 mm
Stack length: 124.7 mm
Mother volume: 185 mm long (max of stack and capillary, plus 2 mm)

**Holes (drilled through every plate)**

4 corner holes, ⌀1.3 mm (radius 0.65 mm), at (±3.5, ±3.5) mm
1 central hole, ⌀0.9 mm (radius 0.45 mm), empty
Corner names, looking downstream with N up and E right:
NW (−x, +y)
NE (+x, +y)
SE (+x, −y)
SW (−x, −y)

**Capillaries (one per corner)**

Quartz (fused silica), 183 mm long, 1150 µm OD (radius 0.575 mm)
Centered on the stack, so they run from −29.15 mm to 153.85 mm relative to the stack front

**WLS filaments**

900 µm diameter (radius 0.45 mm)
T-type: 15 mm long, centered on LYSO layer 9 at 35.95 mm, so it spans 28.45–43.45 mm (layers 8–10)
E-type: full capillary length (the NW corner in the TENERGY build)
The filament depth can be changed with /radical/det/filamentDepth

**Materials**

LYSO: 7.1 g/cm³ (Lu18 Y2 Si10 O50)
Tungsten: G4_W
Tyvek: G4_POLYETHYLENE
Capillary: fused silica, 2.20 g/cm³
DSB1 filament: G4_POLYSTYRENE
LuAG filament: 6.73 g/cm³

**Builds**

DSB1: all four filaments DSB1
LUAG: all four LuAG
MIXED: NE and SW DSB1, NW and SE LuAG
TENERGY: NE, SE and SW DSB1 T-type, with NW DSB1 E-type

**Beam**

Electrons, gun at z = −30 cm
Spot 2.9 mm, momentum spread 1% (Δp/p)
Fiducial cut: 2.5 mm radius at the beam position in the analysis

**Source of the numbers**
Plate counts, sizes, capillary and filament sizes: the repo's APPARATUS_2023.md
Hole layout: the timing paper's Fig. 1c
Tyvek thickness: your group
Filament depth: inferred from the parent paper (layers 8–10), not given exactly
