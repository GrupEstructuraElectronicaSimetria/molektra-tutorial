# Molecular symmetry with Molektra: a hands-on tutorial

Slides and structure files for a two-session tutorial on molecular symmetry, continuous shape measures (CShM), continuous symmetry measures (CSM) and shape maps, using the program **Molektra**.

*Pere Alemany, Institut de Química Teòrica i Computacional (IQTCUB), Universitat de Barcelona*

Each session lasts about two hours, with a 10-minute break. The slides are available in English and in Spanish. Every block ends with a short exercise that students do in Molektra on their own laptops, using the files in this repository.

## What you need

- **Molektra 1.1** installed on your computer. See the Molektra manual and the paper: L. Sánchez-Muñoz, J. Cirera *et al.*, *Dalton Trans.* **2026**, DOI: [10.1039/D6DT02409B](https://doi.org/10.1039/D6DT02409B).
- A copy of this repository: use **Code › Download ZIP** on GitHub, or

  ```bash
  git clone https://github.com/GrupEstructuraElectronicaSimetria/molektra-tutorial.git
  ```

Before the first session, check that you can open `Examples/Cuen3.xyz` in Molektra and press **Shape Measures**.

## Contents

```
.
├── README.md
├── slides/      Session 1 and Session 2 slides, in English and Spanish (PDF and PowerPoint)
├── Examples/    Example files distributed with Molektra (e.g. Cuen3.xyz, MnCl6.xyz)
├── SetA/        Small molecules and model complexes for point groups (Session 1)
├── SetB/        Model distortion series for shape and symmetry measures (Session 2)
└── SetC/        Real crystal structures for the case studies and homework (Sessions 1 and 2)
```

## The two sessions

| Session | Topics | Files used |
|---|---|---|
| **1 · Structure, symmetry and point groups** | Molecular structure and file formats (xyz, PDB, CIF); structural databases; symmetry elements and operations; assigning point groups, common traps, subgroups and tolerance; coordination environments and ideal polyhedra | `SetA`, `Examples`, one file from `SetC` |
| **2 · Measuring shape and symmetry** | Continuous shape measures and how to read them; continuous symmetry measures; shape maps, minimal distortion paths, path deviation Δ and path position φ; case studies on real structures; optional: how chiral is a molecule? | `SetB`, `SetC`, `Examples` |

## Exercises and files

### Session 1

| Exercise | Topic | Files |
|---|---|---|
| 0 | First steps: load, look, measure | `SetA/A05_SF6.xyz` |
| 1 | Adding missing bonds | `SetC/Cu_H2O6_K2SO4.xyz` |
| — | Exploring D₃h in BF₃ | `SetA/A03_BF3` |
| 2 | Seeing the symmetry elements | `SetA/A01_H2O`, `A02_NH3`, `A04_CH4`, `A05_SF6` |
| — | B(OH)₃: what is lost compared with BF₃? | `SetA/A03_BF3`, `A10_BOH3` |
| 3 | Low symmetry and chirality | `SetA/A06_CHFClBr`, `A07_HOCl`, `A08_H2O2`, `A09_meso_CHFCl2` |
| 4 | Predict, then check | `SetA/A11` to `A15` (allene, staggered and eclipsed ethane, *trans*- and *cis*-N₂F₂) |
| 5 | Core or whole molecule? | `SetA/A16_PtCl4`, `A17_CoNO2_6`, `Examples/Cuen3.xyz` |
| 6 | Overlaying an ideal polyhedron | `Examples/Cuen3.xyz` |
| — | Centred (ML₆) or uncentred (L₆) measure? | `SetA/A23_MoO6_offcentre` |
| 7 (optional) | Conformers and high symmetry | `SetA/A18`, `A19` (ferrocene), `A20` (C₆₀), `A21_CO2`, `A22_HCN` |

### Session 2

| Exercise | Topic | Files |
|---|---|---|
| 1 | Which polyhedron? Eight-coordinate Hf | `SetC/Hf_dbm4.cif` |
| 2 | [Cu(en)₃]²⁺ along the Bailar twist | `Examples/Cuen3.xyz` |
| 3 | How fast does S grow? | `SetB/B1_MoCl6_elong_*` |
| 4 | Shape or symmetry? | `SetB/B1_MoCl6_elong_20`, `B5_rectangle_PtCl4` |
| 5 | Which symmetry survives the twist? | `SetB/B3_MoCl6_twist_50`, `B3_MoCl6_twist_30` |
| 6 | Same geometry, different atoms | `SetB/B5_FeN4Cl2_regular` |
| 7 | Drawing a shape map: flattening a tetrahedron | `SetB/B2_CuCl4_trans_*` |
| 8 | Twisting an octahedron | `SetB/B3_MoCl6_twist_*`, `Examples/Cuen3.xyz` |
| 9 | Near the path, but is it a twist? | `SetC/Fe_py4Cl2.xyz` |
| 10 | Two elongated octahedra | `SetC/Cu_H2O6_K2SO4.xyz`, `Fe_py4Cl2.xyz` |
| 11 | Tetrachlorocuprates | `SetC/CuCl4_MPEA_yellow`, `CuCl4_MPEA_green`, `CuCl4_Et2NH2_3anions` |
| 12 | Two [Ni(CN)₅]³⁻ anions in one crystal | `SetC/NiCN5_Cren3_2anions.xyz` |
| 13 (optional) | How chiral is [Cu(en)₃]²⁺? | `Examples/Cuen3.xyz` |
| Homework A | Four-coordinate: tetrahedron or square? | `SetC/NiCl4_NEt4`, `PtCl4_K2`, `Ni_dmg2` |
| Homework B | Five-coordinate: bipyramid or pyramid? | `SetC/Fe_CO5`, `CuCl5_CrNH36`, `SbPh5` |

Homework A and B are meant for the two halves of the class. Their solutions are **not** included in the student slides.

## The structure sets

**Set A** contains small molecules for practising point groups, from H₂O to C₆₀, plus a few model complexes. The geometries are idealised or taken from standard references. `A23_MoO6_offcentre` is a model built for the course: a regular O₆ octahedron with Mo moved 0.300 Å off its centre.

**Set B** contains model structures built for the course. Each series follows one distortion step by step, so that the measures can be compared along it:

| Series | Distortion | Values in the file names | Symmetry kept |
|---|---|---|---|
| `B1_MoCl6_elong_*` | Two *trans* Mo–Cl bonds lengthened | 00 to 20 (% elongation; d₀ = 2.350 Å) | D₄h |
| `B2_CuCl4_trans_*` | Tetrahedron flattened to a square (spread path) | 109 to 180 (*trans* Cl–Cu–Cl angle, degrees) | D₂d |
| `B3_MoCl6_twist_*` | Octahedron twisted to a trigonal prism (Bailar twist) | 60 to 00 (twist angle, degrees) | D₃ |
| `B4_FeC5_berry_*` | Trigonal bipyramid to square pyramid (Berry pseudorotation) | steps along the path | C₂v |
| `B5_*` | Single models: rhombic PtCl₄, regular *trans*-FeN₄Cl₂ octahedron | — | D₂h, D₄h |

The README in `SetB` lists the expected shape and symmetry measures for every file.

**Set C** contains real crystal structures, cleaned for use in Molektra: one complete molecule or ion, no disorder, solvent and counter-ions removed where they are not needed. The README in `SetC` gives the source of each file.

| File | Compound | Source |
|---|---|---|
| `Hf_dbm4.cif` | [Hf(dbm)₄] | Viljoen, Visser, Roodt, *Acta Cryst.* **2010**, E66, m1053 · COD 2227154 |
| `Cu_H2O6_K2SO4.xyz` | K₂[Cu(H₂O)₆](SO₄)₂ (Tutton salt) | Simmons, Stratemeier, Riley, Hitchman, *Inorg. Chem.* **2006**, 45, 1021 · COD 4343907 |
| `Fe_py4Cl2.xyz` | [FeCl₂(py)₄] | Supplementary CIF of the Molektra paper |
| `CuCl4_MPEA_yellow`, `CuCl4_MPEA_green` | (MPEA)₂[CuCl₄], two forms | Harlow, Wells, Watt, Simonsen, *Inorg. Chem.* **1974**, 13, 2106 · CSD MPEACU10, MPEACU11 |
| `CuCl4_Et2NH2_3anions` | (Et₂NH₂)₂[CuCl₄], 120 K | Aldrich *et al.*, *Acta Cryst.* **2016**, E72, 40 · COD 2241422 |
| `NiCN5_Cren3_2anions.xyz` | [Cr(en)₃][Ni(CN)₅]·1.5H₂O | Raymond, Corfield, Ibers, *Inorg. Chem.* **1968**, 7, 1362 · CSD EDCRCN |
| `NiCl4_NEt4` | (NEt₄)₂[NiCl₄] | Stucky, Folkers, Kistenmacher, *Acta Cryst.* **1967**, 23, 1064 · CSD TEACNI |
| `PtCl4_K2` | K₂[PtCl₄] | Dickinson, *J. Am. Chem. Soc.* **1922**, 44, 2404 · COD 1010083 |
| `Ni_dmg2` | Ni(dmg)₂ | Li, Xu, Xu, *Acta Cryst.* **2003**, E59, m1094 · COD 2202758 |
| `Fe_CO5` | Fe(CO)₅ | Donohue, Caron, *Acta Cryst.* **1964**, 17, 663 · COD 2310564 |
| `CuCl5_CrNH36` | [Cr(NH₃)₆][CuCl₅] | Raymond, Meek, Ibers, *Inorg. Chem.* **1968**, 7, 1111 · COD 4343685 |
| `SbPh5` | SbPh₅ | Wheatley, *J. Chem. Soc.* **1964**, 3718 · CSD PHENSB |


## Further reading

- H. Zabrodsky, S. Peleg, D. Avnir, *J. Am. Chem. Soc.* **1992**, 114, 7843. Continuous symmetry measures.
- M. Pinsky, D. Avnir, *Inorg. Chem.* **1998**, 37, 5575. Continuous symmetry measures of the classical polyhedra.
- D. Casanova, J. Cirera, M. Llunell, P. Alemany, D. Avnir, S. Alvarez, *J. Am. Chem. Soc.* **2004**, 126, 1755. Minimal distortion pathways.
- S. Alvarez, P. Alemany, D. Casanova, J. Cirera, M. Llunell, D. Avnir, *Coord. Chem. Rev.* **2005**, 249, 1693. Shape maps and interconversion paths.
- cosymlib documentation: <https://cosymlib.readthedocs.io>

## Licence

The slides are distributed under CC BY 4.0 licence. The structure files in `SetC` come from the sources listed above; please cite the original papers if you use them.
