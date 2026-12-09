<div align="center">

<img src="https://raw.githubusercontent.com/PoliTO-Mines-Collaboration/.github/main/profile/banner.svg" alt="PoliTO x Mines: fission matrix, multiphysics, and digital twins" width="100%"/>

### 🇮🇹 🤝 🇺🇸 Fast, accurate reactor physics, from Torino to the Rockies

[![Politecnico di Torino](https://img.shields.io/badge/Politecnico_di_Torino-17508f?style=for-the-badge&logoColor=white)](https://www.polito.it)
[![Colorado School of Mines](https://img.shields.io/badge/Colorado_School_of_Mines-002554?style=for-the-badge&logoColor=white)](https://www.mines.edu)
[![OpenMC](https://img.shields.io/badge/OpenMC-8fb8ea?style=for-the-badge&logo=python&logoColor=white)](https://openmc.org)
[![Python](https://img.shields.io/badge/Python-14305e?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)

</div>

---

## 🤝 About this collaboration

A joint research effort between the **NEMO group of the Dipartimento Energia at the Politecnico di Torino (Turin, Italy)** and the **M-PRISM group at the Colorado School of Mines**. It pairs PoliTO's strength in **reactor kinetics, multiphysics codes, and thermal-hydraulics** with Mines' **Monte Carlo neutronics and fission-matrix methods**. The shared goal is reactor models that run fast enough to support design studies and, later, digital twins of advanced reactors.

<div align="center">

| 🏛️ **Politecnico di Torino** | 🏔️ **Colorado School of Mines** |
|:---:|:---:|
| Reactor kinetics, FRENETIC, thermal-hydraulics, and heat-pipe microreactor design | OpenMC neutronics, fission-matrix and transient fission-matrix methods, and reactor modeling |

</div>

---

## 🔬 Research themes

<table>
<tr>
<td width="33%" valign="top">

### 🔷 Fission matrix for microreactors
How far can **fission-matrix databases**, built over temperature and control-drum angle, stand in for full Monte Carlo runs of a **heat-pipe microreactor**?

*Published: interpolation, correction ratios, and criticality search.*

</td>
<td width="33%" valign="top">

### 🔗 Multiphysics coupling
Can **transient fission-matrix** neutronics be coupled with thermal-hydraulics, and checked against **FRENETIC**, for transients and flowing fuel?

*In progress.*

</td>
<td width="33%" valign="top">

### 🤖 Digital twins
**AI-assisted, high-fidelity digital twins** for the real-time design and operation of advanced modular reactors.

*Funded project, starting in 2027.*

</td>
</tr>
</table>

---

## 🧩 From Monte Carlo to a digital twin

```mermaid
flowchart LR
    A["⚛️ Monte Carlo<br/>Serpent & OpenMC"] --> B["🔷 Fission-matrix database<br/>temperature & drum angle"]
    B --> C["📐 Interpolation<br/>correction ratios"]
    C --> D["🎯 Criticality search<br/>& transients"]
    D -.-> E["🤖 Digital twin<br/>(planned)"]
    classDef n fill:#14305e,stroke:#8fb8ea,color:#fff,stroke-width:2px;
    classDef p fill:#0b1a2e,stroke:#8fb8ea,color:#fff,stroke-width:2px,stroke-dasharray: 5 5;
    class A,B,C,D n;
    class E p;
```

---

## 📦 What's here

The first repositories will move in as the joint work starts. As in the other M-PRISM collaborations, they will stay private to the collaboration while the work is in progress.

---

## 📖 Publications from the collaboration

| | Publication |
|---|---|
| 🎯 | *The Fission Matrix Method for Criticality Search in Heat-Pipe Micro Reactors*, Vita, Abrate, Mascolino, Walters, Stauff, Franceschini, and Dulla, **Annals of Nuclear Energy** 241 (2027) 112847. [doi:10.1016/j.anucene.2026.112847](https://doi.org/10.1016/j.anucene.2026.112847). A reflector correction ratio handles core-to-reflector temperature differences, and a nested search finds the critical control-drum angle. |
| 📐 | *A Correction Ratio Approach to Fission Matrix Interpolation in Systems with Large Temperature Differences*, Vita, Walters, Mascolino, Roskoff, Franceschini, Abrate, and Dulla, **PHYSOR 2026**, Torino. [doi:10.5281/zenodo.20803590](https://doi.org/10.5281/zenodo.20803590). Two extra fission-matrix runs correct interpolation errors near large temperature gradients. |
| 🛠️ | *FIM4NTRA: A Code for Neutronics Analyses Based on The Fission Matrix Method*, Vita, Abrate, Dulla, Walters, Mascolino, Stauff, and Franceschini, **Transactions of the American Nuclear Society** (Winter Conference 2025). [doi:10.13182/T133-49227](https://doi.org/10.13182/T133-49227). A Python code that builds fission-matrix databases, interpolates them, and runs criticality searches. On the heat-pipe microreactor it found the critical drum angle in 4.3 s, within 4 pcm of the Serpent reference. |

### 🌱 Where it started

*Full-core coupled neutronic/thermal-hydraulic modelling of the EBR-II SHRT-45R transient*, Caron, Bonifetto, Dulla, Mascolino, Ravetto, Savoldi, Valerio, and Zanino, **International Journal of Energy Research** 42 (2018) 134-150. [doi:10.1002/er.3571](https://doi.org/10.1002/er.3571). The first validation of FRENETIC's coupled neutronic and thermal-hydraulic model.

### 🛠️ In progress

> Active and planned work, not yet published results.

- 🔗 **Transient fission matrix coupled with thermal-hydraulics** through NekRS and Cardinal, with sensitivity studies (an MS thesis effort across PoliTO and Mines).
- 🤖 **Machine learning for fission-matrix digital twins** (an MS thesis effort across PoliTO and Mines).
- 🌙 **Neutronics and shielding for lunar fission surface power** (an MS thesis effort across PoliTO and Mines).
- 🌊 **Fission matrix for flowing fuel**, with delayed-neutron precursor drift, checked against FRENETIC (planned).
- 💶 **MAECI U.S.-Italy Science and Technology Cooperation, 2027-2028:** *AI-assisted high-fidelity digital twins for real-time design and operation of advanced modular reactors*. PIs: Roberto Bonifetto (PoliTO) and Valerio Mascolino (Mines). Selected for funding in November 2026.

---

<div align="center">

<sub>🌐 Part of the [M-PRISM](https://github.com/M-PRISM-Colorado-School-of-Mines) research network</sub>

<img src="https://raw.githubusercontent.com/PoliTO-Mines-Collaboration/.github/main/profile/footer.svg" alt="PoliTO x Mines" width="100%"/>

</div>
