# The Terahertz Frontier: THz research for 6G

An interactive, general-audience explainer on terahertz (THz) communications for 6G. It covers:
- the electromagnetic spectrum and where the THz band sits
- why THz bands are attractive for 6G
- molecular (water-vapour) absorption and distance-dependent transmission windows
- channel modelling and an illustrative link-budget calculator
- applications, and published lab milestones

The site is a single self-contained `index.html` with D3 inlined. It works offline and needs no build step.

## Deploy

It's a static site. On Vercel, import this repository with the framework preset "Other". Leave the build command empty, and use the repository root as the output directory. `vercel.json` adds basic security headers.

## About

This is an independent student project by Atharva Badgujar (University at Buffalo), based on published papers. It explains the published work of Prof. Josep M. Jornet and collaborators (Northeastern University) and related groups. It is **not affiliated with or endorsed by** Northeastern University or any of the authors cited.

Charts and calculators are illustrative teaching models, not engineering tools. The numbers on the page are drawn from the cited sources, which are listed in the page footer. These include:
- J. M. Jornet et al., "The Evolution of Applications, Hardware Design, and Channel Modeling for Terahertz (THz) Band Communications and Sensing: Ready for 6G?", arXiv:2406.06105
- I. F. Akyildiz et al., "Terahertz Band Communication: An Old Problem Revisited and Research Directions for the Next Decade", arXiv:2112.13187
- P. Sen et al., "Impact of the Antenna on the Sub-Terahertz Indoor Channel Characteristics: An Experimental Approach", arXiv:2403.04168
- Recommendation ITU-R P.676-12
