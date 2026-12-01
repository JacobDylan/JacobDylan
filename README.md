## Hi, I'm Jacob Murphy

I'm a researcher building **data-efficient, interpretable machine learning for civil engineering and natural hazards**: problems where good data is scarce, every test is expensive, and a black-box prediction isn't enough.

My work combines:

- **Physics-informed machine learning**: putting known physics and design-code knowledge into models of reinforced concrete members (shear in deep beams and walls, circular columns, lap splices, corroded beams).
- **Transfer learning**: reusing what a model learned on a large, related dataset when the one you care about is small, from beam shear and concrete strength to landslide susceptibility.
- **Symbolic regression with gene expression programming**: results come out as readable equations that engineers can check against physics and units, not just as predictions.
- **Natural hazards**: transfer learning for natural hazard mitigation, and disaster education for socially vulnerable populations.

<p>
  <a href="https://JacobMurphy.com"><img src="https://img.shields.io/badge/Website-JacobMurphy.com-1C222B?style=for-the-badge" alt="Website"></a>
  <a href="https://linkedin.com/in/jacobdylanmurphy"><img src="https://img.shields.io/badge/LinkedIn-jacobdylanmurphy-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://orcid.org/0009-0009-5500-1100"><img src="https://img.shields.io/badge/ORCID-0009--0009--5500--1100-A6CE39?style=for-the-badge" alt="ORCID"></a>
</p>

### Research software

Four open-source Streamlit apps built on gene expression programming. Each one runs entirely on your own machine and ships with synthetic demo data, so you can try it right away.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JacobDylan/OpenFormula"><img src="assets/openformula.png" alt="OpenFormula" height="52"></a>
      <p><b>Physics-informed symbolic regression.</b> Start from a known physics or design-code formula and let the search discover the correction terms it's missing.</p>
      <p><a href="https://github.com/JacobDylan/OpenFormula">Repository</a> · <a href="https://doi.org/10.17603/ds2-5qmh-2f34">DOI</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JacobDylan/2M2P"><img src="assets/2m2p.png" alt="2M2P" height="52"></a>
      <p><b>Transfer learning for symbolic regression.</b> Evolves readable equations on a large, related dataset, then adapts them to a small dataset of interest.</p>
      <p><a href="https://github.com/JacobDylan/2M2P">Repository</a> · <a href="https://github.com/JacobDylan/2M2P/releases/tag/v1.0.0">v1.0.0</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JacobDylan/ChiralCode"><img src="assets/chiralcode.png" alt="ChiralCode" height="52"></a>
      <p><b>Inverse-aware symbolic regression.</b> Evolves equations that predict a response and can also be solved backward to recover a design variable.</p>
      <p><a href="https://github.com/JacobDylan/ChiralCode">Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JacobDylan/Unitstrand"><img src="assets/unitstrand.png" alt="Unitstrand" height="52"></a>
      <p><b>Unit-aware symbolic regression.</b> Evolves equations whose physical units actually work out, using dimensional analysis to steer the search.</p>
      <p><a href="https://github.com/JacobDylan/Unitstrand">Repository</a></p>
    </td>
  </tr>
</table>

Publications and talks are listed on my [website](https://JacobMurphy.com) and [ORCID](https://orcid.org/0009-0009-5500-1100).
