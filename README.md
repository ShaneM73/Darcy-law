# Darcy's Law in 3D

Two interactive 3D web apps for learning how groundwater moves through porous media.

**▶ Live site: [shanem73.github.io/Darcy-law](https://shanem73.github.io/Darcy-law/)** · [Darcy's law in 3D](https://shanem73.github.io/Darcy-law/) · [What sets K?](https://shanem73.github.io/Darcy-law/k-explorer.html)

Both apps share a navigation bar at the top, so you can switch between them.

| App | File | What it shows |
|---|---|---|
| **Darcy's Law in 3D** | [`index.html`](index.html) | A rebuild of Henry Darcy's 1856 sand-column experiment. Tanks, piezometers and water particles respond as you change K, Δh, L, diameter and porosity. |
| **What Sets K?** | [`k-explorer.html`](k-explorer.html) | Hydraulic conductivity from the grain up: a pore-scale cube of grains and a layered-aquifer view showing horizontal vs vertical K. |

Each app is a single self-contained HTML file. Open it in any modern browser; it needs an internet connection to load three.js from a CDN. They're hosted on GitHub Pages from the `main` branch.

## Darcy's Law in 3D (`index.html`)

$$Q = K \, A \, \frac{\Delta h}{L}$$

- **Three flow directions:** horizontal; vertical downward (Darcy's original set-up); vertical upward, with the quick-sand condition.
- **Live results:** discharge Q, hydraulic gradient i, Darcy flux q = K·i, seepage velocity v = q/nₑ, travel time, a grain-size estimate from Hazen's rule, and the grain Reynolds number with a warning when Darcy's law stops holding.
- **Vertical modes:** pressure head at the top and bottom of the sand, and the critical gradient (Gₛ − 1)(1 − n).
- **A glossary** defining every symbol and its units.

## What Sets K? (`k-explorer.html`)

$$K = \frac{k \, \rho g}{\mu}, \qquad k = \frac{d_{\text{eff}}^2 \, n^3}{180 \, (1-n)^2} \;\; \text{(Kozeny–Carman)}$$

- **Sediment controls:** median grain size d₅₀, sorting σ<sub>g</sub> (which gives the effective size d<sub>eff</sub> = d₅₀·e<sup>−(ln σg)²/2</sup>) and porosity n, plus presets from gravel to clay.
- **Fluid controls:** fresh water, seawater, saline brine or light crude oil, at 0–60 °C. Water density and viscosity are temperature-dependent.
- **Pore-scale view:** water particles thread through the gaps between packed grains.
- **Layered-aquifer view:** alternating sandy and tight layers give K<sub>h</sub> (arithmetic mean) and K<sub>v</sub> (harmonic mean), and the anisotropy ratio.
- **K scale:** a log scale from 10⁻¹³ to 1 m/s that places your sediment among typical materials.

## Notes and limitations

- Kozeny–Carman assumes rounded grains and clean pores. It overestimates K for clays and ignores fractures and karst conduits, so treat values below about 10⁻⁸ m/s as order-of-magnitude.
- Hazen's rule is an empirical estimate meant for sands.
- Particle speeds in the 3D views are time-scaled so they're visible. The on-screen badge says by how much.
- The column width in the Darcy app is drawn wider than scale.

## Built with

- [three.js](https://threejs.org/) r128 (MIT) and its OrbitControls
- [Archivo](https://fonts.google.com/specimen/Archivo) from Google Fonts
