<p class="research-lead">Experimental research on the physics of solid-state materials. Optical spectra and electrical transients are measured and analyzed with interpretable machine learning to identify the physical mechanisms that determine material and device properties.</p>

::: {.research-theme}

## AI for Spectroscopy

<div class="rs-body">
<ul class="rs-points">
<li class="rs-point"><span class="rs-method">Interpretable deep learning</span> that predicts the electrical conductivity of <span class="rs-mat">carbon-nanotube films</span> from Raman spectra.</li>
<li class="rs-point">Noise reduction of Raman spectra of <span class="rs-mat">2D materials</span> with deep learning that preserves peak positions and widths.</li>
<li class="rs-point">Effect of numerical precision on the results of nonlinear <span class="rs-tech">FDTD</span> simulations (<a class="rs-figref" href="#fig-precision_fdtd">Fig. 1</a>; <a href="publications.html#pub-10">ICML 2026</a>).</li>
</ul>
<div class="rs-figures">
<figure class="rs-fig" id="fig-precision_fdtd">
<button type="button" class="rs-zoom" aria-label="Enlarge figure"><img src="assets/research/precision_fdtd.webp" alt="FP64 versus FP32 results for water geometry optimization and for FDTD transmittance spectra and second-harmonic response of a Kerr medium." loading="lazy"></button>
<figcaption><span class="rs-fig-num">Fig. 1.</span> Single (FP32) versus double (FP64) precision in DFT and nonlinear FDTD simulations. <span class="rs-fig-src"><a href="publications.html#pub-10">ICML 2026</a></span></figcaption>
</figure>
</div>
</div>

:::

::: {.research-theme}

## Optics and Nanospectroscopy

<div class="rs-body">
<ul class="rs-points">
<li class="rs-point">Design and construction of a <span class="rs-tech">second-harmonic imaging</span> setup for noncontact measurement of the electrical state of thin-film transistors in a device array (<a class="rs-figref" href="#fig-shg_scanner">Fig. 2</a>; <a href="publications.html#pub-5">Adv. Sci. 2025</a>).</li>
<li class="rs-point"><span class="rs-tech">Tip-enhanced Raman spectroscopy</span> of defects and strain in <span class="rs-mat">2D materials</span>, with <span class="rs-tech">FDTD</span> simulation of the near field (<a href="publications.html#pub-6">Adv. Mater. 2025</a>; <a href="publications.html#pub-9">Mater. Des. 2026</a>).</li>
</ul>
<div class="rs-figures">
<figure class="rs-fig" id="fig-shg_scanner">
<button type="button" class="rs-zoom" aria-label="Enlarge figure"><img src="assets/research/shg_scanner.webp" alt="Diagram of a scanning second-harmonic imaging system over an array of IGZO transistors, with optical and second-harmonic images of passed and failed devices." loading="lazy"></button>
<figcaption><span class="rs-fig-num">Fig. 2.</span> Second-harmonic imaging of a transistor array; failed devices show a strong signal in the channel. <span class="rs-fig-src"><a href="publications.html#pub-5">Adv. Sci. 2025</a></span></figcaption>
</figure>
</div>
</div>

:::

::: {.research-theme}

## Device Physics

<div class="rs-body">
<ul class="rs-points">
<li class="rs-point">Defect states in <span class="rs-mat">InSnZnO/InGaZnO</span> bilayer transistors and their relation to mobility and bias stability (<a class="rs-figref" href="#fig-defect_band">Fig. 3</a>; <a href="publications.html#pub-8">Surf. Interfaces 2025</a>).</li>
<li class="rs-point">Measurement of defect states by current transient spectroscopy (<span class="rs-tech">PICTS</span>, <span class="rs-tech">DLTS</span>) in oxide and 2D semiconductors (<a class="rs-figref" href="#fig-picts_principle">Fig. 4</a>; <a href="publications.html#pub-1">Sci. Rep. 2023</a>; <a href="publications.html#pub-2">IEEE Trans. Electron Devices 2024</a>; <a href="publications.html#pub-3">ACS Appl. Electron. Mater. 2024</a>).</li>
<li class="rs-point">Carrier-type conversion of <span class="rs-mat">Mo<sub>1−x</sub>W<sub>x</sub>Te<sub>2</sub></span> for complementary transistors.</li>
</ul>
<div class="rs-figures">
<figure class="rs-fig" id="fig-defect_band">
<button type="button" class="rs-zoom" aria-label="Enlarge figure"><img src="assets/research/defect_band.webp" alt="Band alignment of ITZO and IGZO, defect densities versus ITZO thickness, and band diagrams of trapping under bias stress." loading="lazy"></button>
<figcaption><span class="rs-fig-num">Fig. 3.</span> Defect states and bias-stress threshold shifts in ITZO/IGZO thin-film transistors. <span class="rs-fig-src"><a href="publications.html#pub-8">Surf. Interfaces 2025</a></span></figcaption>
</figure>
<figure class="rs-fig" id="fig-picts_principle">
<button type="button" class="rs-zoom" aria-label="Enlarge figure"><img src="assets/research/picts_principle.webp" alt="Schematic of PICTS on an IGZO thin-film transistor, with the light pulse and the resulting current transient." loading="lazy"></button>
<figcaption><span class="rs-fig-num">Fig. 4.</span> Principle of photo-induced current transient spectroscopy (PICTS). <span class="rs-fig-src"><a href="publications.html#pub-1">Sci. Rep. 2023</a></span></figcaption>
</figure>
</div>
</div>

:::


<dialog class="rs-dialog" aria-label="Enlarged figure">
<form method="dialog"><button class="rs-dialog-close" aria-label="Close">&times;</button></form>
<img alt="">
<p class="rs-dialog-cap"></p>
</dialog>
<script>
(() => {
  const dialog = document.querySelector(".rs-dialog");
  if (!dialog || !dialog.showModal) return;
  document.documentElement.classList.add("rs-js");
  const img = dialog.querySelector("img"), cap = dialog.querySelector(".rs-dialog-cap");
  document.querySelectorAll(".rs-zoom").forEach(button => button.addEventListener("click", () => {
    const thumb = button.querySelector("img");
    img.src = thumb.currentSrc || thumb.src;
    img.alt = thumb.alt;
    cap.innerHTML = button.closest("figure").querySelector("figcaption").innerHTML;
    dialog.showModal();
  }));
  dialog.addEventListener("click", event => { if (event.target === dialog) dialog.close(); });
})();
</script>
