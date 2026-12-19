# Meta-Abelian-Tricycles

More info available upon request, doc will be updated as results are finalized.


For finite group G with N = |G| elements, an element of F₂[G] is a set of group elements. The product in F₂[G] is 

    a · b = Σ_{h ∈ a} Σ_{h' ∈ b} (h·h')
    
In general a·b ≠ b·a, so a and b must commute for equality without G being abelian.

    
Each leg acts on F₂^N (vectors indexed by G) by multiplication:

    L(a)[h·g, g] = 1  for each h ∈ a        left multiplication,  x ↦ a·x
    R(b)[g·h, g] = 1  for each h ∈ b        right multiplication, x ↦ x·b

These follow the multiplication rules:
1. L(a)L(a') = L(a·a').
2. R(b)R(b') = R(b'·b).
3. L(a)R(b) = R(b)L(a) for all a, b, by associativity: (a·x)·b = a·(x·b).
4. L(a)L(u) = L(u)L(a) if and only if a·u = u·a in F₂[G].

The code uses A = L(a), B = R(b), C = L(u), with a·u = u·a required (via an abelian subgroup holding a and u, or a central u):

    H_X = [ A   B   C  ]         H_Z = [ Bᵀ  Aᵀ  0  ]
                                       [ Cᵀ  0   Aᵀ ]
                                       [ 0   Cᵀ  Bᵀ ]

The blocks of H_X·H_Zᵀ are AB + BA, AC + CA and BC + CB. The first and third vanish because left and right multiplication always commute, and the second vanishes because a·u = u·a. So H_X·H_Zᵀ = 0.





d_Z is exact for every code unless a range is shown, and d_X is exact where one number is shown, else proven lower bound via best witness.

Yield: number of logical CCZs per application, exact unless range is given.

Degree: max CCZs on one qubit.

Depth: greedy schedule of the archived CCZ circuit. Stabilizer matrices (H_X, H_Z, L_X, L_Z) for every code and the circuit files below are in the archive folder (stabilizers/, circuits/).

| code | family | [[n, k, (d_X, d_Z)]] | yield | construction | gates | max degree (per block) | depth | circuit |
|---|---|---|---|---|---|---|---|---|
| Z16_9Z4_n192k12_NA03 | NATT metacyclic (Z₁₆ ⋊₉ Z₄) | [[192,12,(16,8)]] | none found |  |  |  |  |  |
| Z12_7Z6s6_n216k12_c349 | NATT non-split metacyclic (Z₁₂ · Z₆ (y⁶ = x⁶, yxy⁻¹ = x⁷)) | [[216,12,(16,8)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 3456 | 74 (24/74/24) | 86 | `Z12_7Z6s6_n216k12_c349__labelled-pair_controlled-CZ_index-2_D=3__y2_deg74.npy` |
| Z35_29Z2_n210k9_NA12 | NATT metacyclic (Z₃₅ ⋊₂₉ Z₂) | [[210,9,(18–25,8)]] | none found |  |  |  |  |  |
| Dic20_n240k9_c404 | NATT dicyclic (Dic₂₀) | [[240,9,(14–20,8)]] | 3 | labelled-pair controlled-CZ, index-4, D=2 | 2240 | 22 (16/22/16) | 27 | `Dic20_n240k9_c404__labelled-pair_controlled-CZ_index-4_D=2__y3_deg22.npy` |
| Z20_11Z4_n240k9_NA13 | NATT metacyclic (Z₂₀ ⋊₁₁ Z₄) | [[240,9,(16–20,8)]] | 1 | labelled-pair controlled-CZ, index-2, D=3 | 3360 | 39 (26/39/26) | 45 | `Z20_11Z4_n240k9_NA13__labelled-pair_controlled-CZ_index-2_D=3__y1_deg39.npy` |
| Z27_10Z3_n243k9_NA04 | NATT metacyclic (Z₂₇ ⋊₁₀ Z₃) | [[243,9,(16–22,9)]] | 3 | labelled-pair controlled-CZ, index-3, D=3 | 4374 | 162 (27/162/27) | 171 | `Z27_10Z3_n243k9_NA04__labelled-pair_controlled-CZ_index-3_D=3__y3_deg162.npy` |
| Z4_3Z10s2_n120k6_c181 | NATT non-split metacyclic (Z₄ · Z₁₀ (y¹⁰ = x², yxy⁻¹ = x³)) | [[120,6,(16,7)]] | 2 | labelled-pair controlled-CZ, index-4, D=3 | 840 | 21 (21/15/21) | 26 | `Z4_3Z10s2_n120k6_c181__labelled-pair_controlled-CZ_index-4_D=3__y2_deg21.npy` |
| Z4_3Z10s2_n120k6_NA05 | NATT non-split metacyclic (Z₄ · Z₁₀ (y¹⁰ = x², yxy⁻¹ = x³)) | [[120,6,(17,7)]] | 2 | labelled-pair controlled-CZ, index-4, D=3 | 1120 | 26 (21/26/21) | 30 | `Z4_3Z10s2_n120k6_NA05__labelled-pair_controlled-CZ_index-4_D=3__y2_deg26.npy` |
| Z24_17Z2_n144k6_NA02 | NATT metacyclic (Z₂₄ ⋊₁₇ Z₂) | [[144,6,(16,8)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 1920 | 37 (24/37/24) | 45 | `Z24_17Z2_n144k6_NA02__labelled-pair_controlled-CZ_index-2_D=3__y2_deg37.npy` |
| Z3_2Z18_n162k6_NA10 | NATT metacyclic (Z₃ ⋊₂ Z₁₈) | [[162,6,(18,8)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 2592 | 49 (24/49/24) | 52 | `Z3_2Z18_n162k6_NA10__labelled-pair_controlled-CZ_index-2_D=3__y2_deg49.npy` |
| Z4_3Z14s2_n168k6_NA11 | NATT non-split metacyclic (Z₄ · Z₁₄ (y¹⁴ = x², yxy⁻¹ = x³)) | [[168,6,(20–22,8)]] | none found |  |  |  |  |  |
| Z32_17Z2_n192k6_NA01 | NATT metacyclic (Z₃₂ ⋊₁₇ Z₂) | [[192,6,(17,9)]] | none found |  |  |  |  |  |
| Z33_23Z2_n198k6_NA06 | NATT metacyclic (Z₃₃ ⋊₂₃ Z₂) | [[198,6,(18–22,9)]] | 2 | labelled-pair controlled-CZ, index-2, D=2 | 1782 | 38 (18/38/18) | 40 | `Z33_23Z2_n198k6_NA06__labelled-pair_controlled-CZ_index-2_D=2__y2_deg38.npy` |
| Z4_3Z18s2_n216k6_c361 | NATT non-split metacyclic (Z₄ · Z₁₈ (y¹⁸ = x², yxy⁻¹ = x³)) | [[216,6,(18–24,10)]] | none found |  |  |  |  |  |
| Z36_19Z2_n216k6_NA07 | NATT metacyclic (Z₃₆ ⋊₁₉ Z₂) | [[216,6,(18–29,9)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 3888 | 116 (27/116/27) | 118 | `Z36_19Z2_n216k6_NA07__labelled-pair_controlled-CZ_index-2_D=3__y2_deg116.npy` |
| Z19_18Z4_n228k6_NA08 | NATT metacyclic (Z₁₉ ⋊₁₈ Z₄) | [[228,6,(16–28,9)]] | 2 | labelled-pair controlled-CZ, index-2, D=2 | 2736 | 126 (18/126/18) | 127 | `Z19_18Z4_n228k6_NA08__labelled-pair_controlled-CZ_index-2_D=2__y2_deg126.npy` |
| Z39_14Z2_n234k6_NA09 | NATT metacyclic (Z₃₉ ⋊₁₄ Z₂) | [[234,6,(18–26,9)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 4212 | 71 (27/71/27) | 72 | `Z39_14Z2_n234k6_NA09__labelled-pair_controlled-CZ_index-2_D=3__y2_deg71.npy` |
| Z4_3Z2xZ10_n240k6_NA00 | NATT product ((Z₄ ⋊₃ Z₂) × Z₁₀) | [[240,6,(16–30,10)]] | none found |  |  |  |  |  |
| Z21_13Z4_n252k6_NA15 | NATT metacyclic (Z₂₁ ⋊₁₃ Z₄) | [[252,6,(16–28,10)]] | 2 | labelled-pair controlled-CZ, index-2, D=3 | 5040 | 252 (30/252/30) | 268 | `Z21_13Z4_n252k6_NA15__labelled-pair_controlled-CZ_index-2_D=3__y2_deg252.npy` |
| Z40_21Z2_n240k8_NA14 | NATT metacyclic (Z₄₀ ⋊₂₁ Z₂), abelian-equivalence undetermined | [[240,8,(16,10–11)]] | none found |  |  |  |  |  |


## Good codes found that are equivalent to abelian tricycles

These were found as non-abelian tricycles but are qubit-permutation-equivalent to a tricycle on the abelian group listed.

| code | equivalent abelian group | family | [[n, k, (d_X, d_Z)]] | yield | construction | gates | max degree (per block) | depth | circuit |
|---|---|---|---|---|---|---|---|---|---|
| Dic18_n216k12_c320 | Z₃₆ × Z₂ | NATT dicyclic (Dic₁₈) | [[216,12,(16,8)]] | 4 | labelled-pair controlled-CZ, index-2, D=3 | 2880 | 37 (24/37/24) | 39 | `Dic18_n216k12_c320__labelled-pair_controlled-CZ_index-2_D=3__y4_deg37.npy` |
| Dic18_n216k12_c321 | Z₃₆ × Z₂ | NATT dicyclic (Dic₁₈) | [[216,12,(16–22,8)]] | 4 | labelled-pair controlled-CZ, index-2, D=2 | 2304 | 36 (16/36/16) | 44 | `Dic18_n216k12_c321__labelled-pair_controlled-CZ_index-2_D=2__y4_deg36.npy` |
| Dic20_n240k12_c397 | Z₄₀ × Z₂ | NATT dicyclic (Dic₂₀) | [[240,12,(14–17,8)]] | 4 | labelled-pair controlled-CZ, index-4, D=2 | 1920 | 22 (16/22/16) | 26 | `Dic20_n240k12_c397__labelled-pair_controlled-CZ_index-4_D=2__y4_deg22.npy` |
| Dic18_n216k9_c334 | Z₃₆ × Z₂ | NATT dicyclic (Dic₁₈) | [[216,9,(16–18,8)]] | 2 | labelled-pair controlled-CZ, index-4, D=1 | 1152 | 19 (8/19/8) | 19 | `Dic18_n216k9_c334__labelled-pair_controlled-CZ_index-4_D=1__y2_deg19.npy` |
| Dic20_n240k9_c418 | Z₄₀ × Z₂ | NATT dicyclic (Dic₂₀) | [[240,9,(14–20,8)]] | 3 | labelled-pair controlled-CZ, index-4, D=2 | 2080 | 40 (17/40/17) | 40 | `Dic20_n240k9_c418__labelled-pair_controlled-CZ_index-4_D=2__y3_deg40.npy` |
| natt108 | Z₁₂ × Z₃ | NATT, metacyclic Z₆ ⋊₅ Z₆ | [[108,6,(12,6)]] | 3 | controlled-CZ, ladder (3 terms) | 864 | 12 (12/12/12) | 17 | `natt108__controlled-CZ_ladder_3_terms__y3_deg12.npy` |
| Dic12_n144k6_c202 | Z₂₄ × Z₂ | NATT dicyclic (Dic₁₂) | [[144,6,(20,8)]] | 3 | labelled-pair controlled-CZ, index-4, D=2 | 1536 | 21 (16/21/16) | 24 | `Dic12_n144k6_c202__labelled-pair_controlled-CZ_index-4_D=2__y3_deg21.npy` |
| Dic12_n144k6_c214 | Z₄₈ | NATT dicyclic (Dic₁₂) | [[144,6,(14,7)]] | 3 | labelled-pair controlled-CZ, index-2, D=2 | 1344 | 15 (14/15/14) | 22 | `Dic12_n144k6_c214__labelled-pair_controlled-CZ_index-2_D=2__y3_deg15.npy` |
| dz8_c5 | Z₆₄ | NATT d_Z=8 family (Z₆₄) | [[192,6,(16–21,8)]] | 3 | controlled-CZ, ladder | 2048 | 16 (16/12/16) | 23 | `dz8_c5__controlled-CZ_ladder__y3_deg16.npy` |
| Z12_7Z6s6_n216k6_c354 | Z₂₄ × Z₃ | NATT non-split metacyclic (Z₁₂ · Z₆ (y⁶ = x⁶, yxy⁻¹ = x⁷)) | [[216,6,(18–24,10)]] | none found |  |  |  |  |  |
| Dic18_n216k6_c326 | Z₃₆ × Z₂ | NATT dicyclic (Dic₁₈) | [[216,6,(17,9)]] | 2 | labelled-pair controlled-CZ, index-2, D=1 | 1296 | 13 (9/13/9) | 14 | `Dic18_n216k6_c326__labelled-pair_controlled-CZ_index-2_D=1__y2_deg13.npy` |
| dz8_c1 | Z₇₈ | NATT d_Z=8 family (Z₃₉ ⋊₃₈ Z₂) | [[234,6,(16–22,8)]] | 2 | controlled-CZ | 1248 | 8 (8/8/8) | 13 | `dz8_c1__controlled-CZ__y2_deg8.npy` |
| Dic20_n240k6_c427 | Z₄₀ × Z₂ | NATT dicyclic (Dic₂₀) | [[240,6,(18–25,10)]] | 3 | labelled-pair controlled-CZ, index-4, D=2 | 3200 | 36 (20/36/20) | 40 | `Dic20_n240k6_c427__labelled-pair_controlled-CZ_index-4_D=2__y3_deg36.npy` |
| dz8_c2 | Z₄₀ × Z₂ | NATT d_Z=8 family (Dih(Z₂₀ × Z₂)) | [[240,6,(16–24,8)]] | 2 | STCP | 1920 | 8 (8/8/8) | 8 | `dz8_c2__STCP__y2_deg8.npy` |
| dz8_c4 | Z₂₀ × Z₂ × Z₂ | NATT d_Z=8 family (Z₂₀ ⋊₁₉ Z₄) | [[240,6,(16–20,8)]] | 2 | controlled-CZ | 1280 | 8 (8/8/8) | 12 | `dz8_c4__controlled-CZ__y2_deg8.npy` |
| dz8_c3 | Z₈₀ | NATT d_Z=8 family (Z₄₀ ⋊₃₉ Z₂) | [[240,6,(16–22,8)]] | 2 | controlled-CZ | 1280 | 8 (8/8/8) | 13 | `dz8_c3__controlled-CZ__y2_deg8.npy` |
| Dic20_n240k6_c396 | Z₈₀ | NATT dicyclic (Dic₂₀) | [[240,6,(14–25,8)]] | 2 | labelled-pair controlled-CZ, index-4, D=1 | 1280 | 9 (8/9/8) | 13 | `Dic20_n240k6_c396__labelled-pair_controlled-CZ_index-4_D=1__y2_deg9.npy` |
