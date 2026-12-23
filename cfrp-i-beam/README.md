# Carbon fiber I-beam

2nd of 30+ teams, Materials and Manufacturing Processes design contest, Seoul National University, 2025

The task was a light beam that holds as much as possible in three-point bending. Ours weighed **114 g and carried 139.4 kg**, about 1,220 times its own weight.

It never snapped. At the end it gave in to the load and warped, much like the shape my ANSYS analysis had shown.

![The finished carbon fiber I-beam](finished_beam.jpg)

| | |
|---|---|
| Beam | carbon fiber I-section with a reinforced center, 550 mm long |
| Mass | 114 g |
| Load carried | 139.4 kg |
| How it gave way | warped under the load, no fracture |
| Design study | nine sets of dimensions, predicted deflection cut from 1.765 to 1.547 mm |
| Team | six people. I did the ANSYS analysis |

## What the analysis showed

![Normal stress along the beam in ANSYS](ansys_stress.png)

*Normal stress along the beam. The supports are at the two ends and the load comes down on the block in the middle.*

- The highest tension (921 MPa) and the highest compression are both right beside the loading block.
- The top flange is being squeezed, and it goes wavy on both sides of the block. The real beam gave way by warping too.

## Why the center is reinforced

In three-point bending the moment grows in a straight line from the supports to the middle:

```math
M(x) = \frac{P x}{2}, \qquad M_\text{max} = \frac{P L}{4}
```

The middle works hardest, so that is where extra material pays off. The flanges carry the bending, tension below and compression above, and the web keeps them apart.

## What the nine designs gained

For the same load and span, deflection goes down as bending stiffness goes up:

```math
\delta = \frac{P L^3}{48\,EI} \quad\Rightarrow\quad \frac{(EI)_\text{final}}{(EI)_\text{start}} = \frac{1.765}{1.547} = 1.14
```

The final dimensions made the beam 14% stiffer than the first set.

## Checking the numbers

Load to weight:

```math
\frac{139.4\ \text{kg}}{0.114\ \text{kg}} = 1223
```

Largest possible bending moment. The load is 139.4 × 9.81 = 1,367 N, and the supports can't be further apart than the beam is long:

```math
M_\text{max} \le \frac{1367 \times 0.550}{4} = 188\ \text{N·m}
```

## What I would do next

- **Run a buckling analysis.** The beam warped instead of snapping, so its shape gave way before the fibers did. A stress plot doesn't say at what load that happens, and a buckling analysis would.
- **Test more than one beam.** Hand layup varies from part to part, and one result can't show by how much.
