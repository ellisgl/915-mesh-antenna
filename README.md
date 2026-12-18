# 915 MHz Meshcore Antenna (Stacked Diamond-Element Collinear Antenna)

This design has not been built in real-life (I would love to see y'all builds!), and the following simulation numbers are yet to be confirmed, so take them with a grain a salt.

## Visualizations

[Assembled view, cutaway, orbit video, and editable 3D assets](renderings/) based on the NEC model. The enclosure and feed routing are illustrative.

## Simulation Results:
| Antenna Profile | 3D Rendered Cutaway |
| --- | --- |
| ![Virtual Antenna Profile](/Antenna%20Profile.png) | ![Cutaway showing two stacked, flat copper diamond stages inside the shell and illustrative feed routing](renderings/antenna-cutaway.png) |

![Simulation Performance Graphs](/Sim%20Performance%20Graphs.png  )
![Simulation X Radiation Pattern](/Radiation%20Pattern%20-%20X.png)
![Simulation Z Radiation Pattern](/Radiation%20Pattern%20-%20Z.png)

| Freq (MHz) | Gain (dB) | VSWR | Impedance (Ohm) |
|------------|-----------|------|-----------------|
| 902.125    | 7.91      | 1.28 | 47.4            | 
| 905.820    | 7.93      | 1.13 | 48.5            |
| 906.875    | 7.94      | 1.10 | 48.4            |
| 909.350    | 7.95      | 1.05 | 47.7            |
| 910.525    | 7.95      | 1.06 | 47.1            |
| 915.000    | 7.97      | 1.18 | 44.2            |
| 920.075    | 7.97      | 1.32 | 40.1            |
| 928.000    | 7.96      | 1.52 | 35.4            |


## Build Guide:
### 1. The shape is flat

Every wire in this design lies in a single plane. Each of the two stacked stages is one continuous zigzag of wire bent flat into an asymmetric diamond — no 3D shaping, just cut, bend at the marked points, and solder.

### 2. Materials

- Bare copper or brass wire/rod, **2.0 mm diameter (1.0 mm radius, ~12 AWG)**.
- Non-conductive mast/boom (fiberglass or PVC) — design assumes free space, no metal mast, no ground plane.
- 50 Ω coax (e.g. RG-8X) or twin-lead for the internal phasing harness.
- Solder or crimp connectors for wire joints and coax taps.

### 3. Cut list (per stage — build TWO identical stages)

Dimensions relative to that stage's own bottom tip (0 mm). These are unchanged from the 0.655 mm version — only the wire diameter changed, not the geometry.

| Piece | Description | Length | Segments (NEC ref) |
|---|---|---:|---|
| Outer leg (bottom-left) | vertical, bottom-left tip up to lower arm | 164.4 mm | tag 6 |
| Outer leg (bottom-right) | vertical, mirror of above | 164.4 mm | tag 7 |
| Lower arm (left) | horizontal, lower arm to spine bottom | 24.2 mm | tag 8 |
| Lower arm (right) | horizontal, spine bottom to lower arm | 24.2 mm | tag 9 |
| **Feed spine** | vertical, spine bottom to spine top — **feedpoint at its exact center** | 48.4 mm | tag 1 |
| Upper arm (left) | horizontal, spine top to upper arm | 48.4 mm | tag 4 |
| Upper arm (right) | horizontal, upper arm to spine top | 48.4 mm | tag 5 |
| Outer leg (top-left) | vertical, upper arm up to top-left tip | 164.4 mm | tag 2 |
| Outer leg (top-right) | vertical, mirror of above | 164.4 mm | tag 3 |

Total wire per stage ≈ 851 mm; both stages ≈ 1.70 m of 2 mm diameter wire.

**Overall shape per stage:** narrow "V" at the bottom (48.4 mm across) opening at the feed spine into a wider "V" at the top (96.8 mm across) — 377.1 mm tall.

### 4. Assembly sequence

1. **Build the lower half** of one stage: solder the two bottom outer legs to their lower arms, then join both lower arms to the bottom end of the feed spine. This forms a "Y" open at the top.
2. **Build the upper half**: join the two upper arms to the top end of the feed spine, then solder the top outer legs onto the ends of the upper arms.
3. That's one complete flat stage. Repeat for the second, identical stage.
4. Mount Stage 1 with its bottom tip at your reference height (e.g. bottom of your mast attachment).
5. Mount Stage 2 directly above, same flat plane, with its own bottom tip **101.8 mm above Stage 1's top tip** (Stage 2's lower arms land 478.9 mm from Stage 1's bottom tip overall).
6. Secure both stages to the non-conductive mast/boom, keeping the whole assembly flat and vertical.

### 5. Feed network

Internal phasing harness from a common feed port to each stage's feed-spine center:

- Port → Stage 1 feed spine center: electrical length **0.961149 m**
- Port → Stage 2 feed spine center: electrical length **1.003569 m**

Physically this is a coax (or open-wire) harness running up the mast, tapping into the center of each stage's feed spine at these lengths, driving both stages in phase for the stacked-gain pattern. If using real coax, divide these electrical lengths by your cable's velocity factor (typically 0.66–0.85) to get the physical length to cut. These values are now final — no further tuning needed at VSWR 1.06.

### 6. Mounting

Bottom tip of the assembly sits 3.000 m above your reference point (e.g. a 3 m mast). This is only a mounting height; free-space tuning is unaffected by it.

### 7. Before you cut

- Wire gauge and phasing lengths above are both final for this design — no longer pending.
- Cut wire slightly long and trim after test-fitting; real solder joints and bend radii add a small amount of unaccounted length versus the ideal point-to-point NEC model.
- Expect VSWR below ~1.3 across roughly 902–920 MHz, so normal build tolerances shouldn't knock you out of spec.
