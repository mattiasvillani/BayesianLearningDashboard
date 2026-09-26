---
title: MLE - Gaussian data
toc: false
---

# Maximum Likelihood — Gaussian data

```js
import {mvcolors} from "../components/mvcolors.js";
```

```js
const muDomain = [-2, 2];
const sigma2Domain = [0.05, 3];
const numBins = 24;
```

```js
const rng = d3.randomLcg(20240516 + regenerate);
const normalDraw = d3.randomNormal.source(rng)(muDgp, Math.sqrt(sigma2Dgp));
const fullData = Array.from({length: 1000}, () => normalDraw());
// Histogram range follows the data generating process: μ* ± 4σ*, rounded out to whole numbers
const xDomain = [Math.floor(muDgp - 4 * Math.sqrt(sigma2Dgp)), Math.ceil(muDgp + 4 * Math.sqrt(sigma2Dgp))];
```

<div class="grid grid-cols-2" style="align-items: start;">

<div style="display: flex; flex-direction: column; gap: 1rem;">

<div class="card" style="margin: 0;">

**Model**<br>
${tex`X_1,\ldots,X_n \mid \mu,\sigma^2 \sim \operatorname{N}(\mu,\sigma^2)`}

</div>

<div class="card" style="margin: 0;">

<b>${html`Data generating process: ${tex`\operatorname{N}(\mu^\star,\sigma^{2\star})`}`}</b>
<div style="display: flex; align-items: center; gap: 1rem;">
<div class="data-sliders" style="flex: 1; min-width: 0;">
${nInput}
${muDgpInput}
${sigma2DgpInput}
</div>
${regenerateInput}
</div>

<b>Selected parameter values for evaluating fit</b>
<div class="data-sliders">
${muInput}
${sigma2Input}
</div>

<b>Plot settings</b>
${rightPlotInput}
${showMLEInput}

```js
const nInput = Inputs.range([2, 1000], {value: 20, step: 1, label: tex`n`});
const n = view(nInput);
```

```js
// Kept inside the contour plot's (μ, σ²) range so the MLE usually lands on the plot
const muDgpInput = Inputs.range([-1.5, 1.5], {value: 0, step: 0.01, label: tex`\mu^\star`});
const muDgp = view(muDgpInput);
```

```js
const sigma2DgpInput = Inputs.range([0.1, 2], {value: 1, step: 0.01, label: tex`\sigma^{2\star}`});
const sigma2Dgp = view(sigma2DgpInput);
```

```js
const muInput = Inputs.range(muDomain, {value: 1, step: 0.01, label: tex`\mu`});
const mu = view(muInput);
```

```js
const sigma2Input = Inputs.range(sigma2Domain, {value: 2, step: 0.01, label: tex`\sigma^2`});
const sigma2 = view(sigma2Input);
```

```js
const regenerateInput = Inputs.button(html`Simulate<br>new dataset`);
const regenerate = view(regenerateInput);
```

```js
const rightPlotInput = Inputs.radio(["likelihood", "log-likelihood", "average likelihood"], {value: "likelihood"});
const rightPlotChoice = view(rightPlotInput);
```

```js
const showMLEInput = Inputs.toggle({label: "show ML fit", value: false});
const showMLE = view(showMLEInput);
```

</div>

</div>

<div class="card">

```js
const data = fullData.slice(0, n);
const xbar = d3.mean(data);
const s2ml = d3.mean(data, (x) => (x - xbar) ** 2);
const muMLE = xbar;
const sigma2MLE = s2ml;
// Σ(x_i - μ)² = n(s²_ML + (x̄ - μ)²), so the log-likelihood only needs x̄ and s²_ML
function loglik(m, s2) {
  return -(n / 2) * Math.log(2 * Math.PI * s2) - (n / (2 * s2)) * (s2ml + (xbar - m) ** 2);
}
const loglikMax = loglik(muMLE, sigma2MLE);
function avgProb(m, s2) {
  return Math.exp(loglik(m, s2) / n);
}
// Scaled by the maximized likelihood, since the raw likelihood underflows to 0 for large n;
// the scaling doesn't change the shape of the contours
function likelihood(m, s2) {
  return Math.exp(loglik(m, s2) - loglikMax);
}
```

**Likelihood**<br>
${tex`p(x_1,\ldots,x_n \mid \mu,\sigma^2) = (2\pi\sigma^2)^{-n/2} \exp\Big(-\dfrac{1}{2\sigma^2}\sum_i (x_i-\mu)^2\Big)`}

**Log-likelihood**<br>
${tex`\ell(\mu,\sigma^2) = -\dfrac{n}{2}\log(2\pi\sigma^2) - \dfrac{1}{2\sigma^2}\sum_i (x_i-\mu)^2`}

**Maximum likelihood estimates (MLE)**<br>
${tex`\hat\mu = \bar x = ${muMLE.toPrecision(3)}`}<br>
${tex`\hat\sigma^2 = \dfrac{1}{n}\sum_i (x_i-\bar x)^2 = ${sigma2MLE.toPrecision(3)}`}

**Asymptotic distribution of the MLE**<br>
${tex`\hat\mu\ \overset{\text{approx}}{\sim}\ \mathcal{N}\Big(\mu,\ \dfrac{\sigma^2}{n}\Big), \quad \text{se}(\hat\mu) \approx \dfrac{\hat\sigma}{\sqrt{n}} = ${Math.sqrt(sigma2MLE / n).toPrecision(3)}`}<br>
${tex`\hat\sigma^2\ \overset{\text{approx}}{\sim}\ \mathcal{N}\Big(\sigma^2,\ \dfrac{2\sigma^4}{n}\Big), \quad \text{se}(\hat\sigma^2) \approx \hat\sigma^2\sqrt{\dfrac{2}{n}} = ${(sigma2MLE * Math.sqrt(2 / n)).toPrecision(3)}`}

</div>

</div>

<div class="card" style="margin-top: 1rem;">

<div style="display: flex; gap: 1rem;">
  <div style="flex: 1;">

```js
const binWidth = (xDomain[1] - xDomain[0]) / numBins;
const binGen = d3.bin().domain(xDomain).thresholds(d3.range(xDomain[0], xDomain[1] + binWidth, binWidth));
const dataFreq = binGen(data).map((b) => ({x0: b.x0, x1: b.x1, density: b.length / (data.length * binWidth), type: "Data"}));
const pdfGrid = d3.range(xDomain[0], xDomain[1], (xDomain[1] - xDomain[0]) / 200);
function normalPdf(x, m, s2) {
  return Math.exp(-((x - m) ** 2) / (2 * s2)) / Math.sqrt(2 * Math.PI * s2);
}
const selectedPdf = pdfGrid.map((xv) => ({x: xv, p: normalPdf(xv, mu, sigma2), type: "Selected (μ, σ²)"}));
const mlePdf = showMLE ? pdfGrid.map((xv) => ({x: xv, p: normalPdf(xv, muMLE, sigma2MLE), type: "MLE of (μ, σ²)"})) : [];
```

```js
Plot.plot({
  width: Math.min(440, width),
  title: "Data distribution",
  x: {label: "x", domain: xDomain},
  y: {label: "density", zero: true},
  color: {
    legend: true,
    domain: showMLE ? ["Data", "Selected (μ, σ²)", "MLE of (μ, σ²)"] : ["Data", "Selected (μ, σ²)"],
    range: showMLE ? [mvcolors[0], mvcolors[1], mvcolors[2]] : [mvcolors[0], mvcolors[1]]
  },
  marks: [
    Plot.ruleY([0]),
    Plot.rectY(dataFreq, {x1: "x0", x2: "x1", y: "density", fill: "type"}),
    Plot.line(selectedPdf, {x: "x", y: "p", stroke: "type", strokeWidth: 2.5}),
    Plot.line(mlePdf, {x: "x", y: "p", stroke: "type", strokeWidth: 2.5})
  ]
})
```

  </div>
  <div style="flex: 1;">

```js
const rightMode = rightPlotChoice === "log-likelihood" ? "loglik" : rightPlotChoice === "likelihood" ? "likelihood" : "avgProb";
const rightPlotTitle = rightMode === "loglik" ? "Log-likelihood function" : rightMode === "likelihood" ? "Likelihood function" : "Average likelihood for a single observation";
const rightFn = rightMode === "loglik" ? loglik : rightMode === "likelihood" ? likelihood : avgProb;
// Contour levels: fractions of the peak for the likelihood; for the log-likelihood and
// average likelihood, quantiles of the values over the plotted grid, which spreads the
// contours evenly over the plot instead of bunching them up where the surface drops steeply
const gridValues = d3.range(muDomain[0], muDomain[1], (muDomain[1] - muDomain[0]) / 60)
  .flatMap((m) => d3.range(sigma2Domain[0], sigma2Domain[1], (sigma2Domain[1] - sigma2Domain[0]) / 60).map((s2) => rightFn(m, s2)));
const contourLevels = rightMode === "likelihood"
  ? [0.01, 0.05, 0.15, 0.3, 0.5, 0.7, 0.9]
  : [0.1, 0.25, 0.4, 0.55, 0.7, 0.8, 0.9, 0.95, 0.98, 0.995].map((q) => d3.quantile(gridValues, q));
// Value labels next to the dots. The likelihood is formatted from the log-likelihood, since the
// raw likelihood underflows to 0 for large n
function formatLikelihood(ll) {
  const log10 = ll / Math.LN10;
  const exponent = Math.floor(log10);
  return exponent >= -3 ? Math.exp(ll).toPrecision(3) : `${(10 ** (log10 - exponent)).toFixed(2)}e${exponent}`;
}
function valueLabel(m, s2) {
  return rightMode === "likelihood" ? `L = ${formatLikelihood(loglik(m, s2))}`
    : rightMode === "loglik" ? `ℓ = ${loglik(m, s2).toFixed(2)}`
    : `avg. prob = ${avgProb(m, s2).toPrecision(3)}`;
}
// Put the label on the side of the dot facing the middle of the plot so it isn't cut off at the edge
function valueText(m, s2, color) {
  const right = m < (muDomain[0] + muDomain[1]) / 2;
  return Plot.text([{x: m, y: s2}], {
    x: "x", y: "y", text: () => valueLabel(m, s2), fill: color,
    textAnchor: right ? "start" : "end", dx: right ? 9 : -9,
    fontSize: 13, fontWeight: 600, stroke: "var(--theme-background-alt)", strokeWidth: 4, paintOrder: "stroke"
  });
}
```

<h2 style="font-size: 15px; font-weight: 500; margin: 0 0 0.5rem;">${rightPlotTitle}</h2>

${Plot.legend({color: {domain: showMLE ? ["Selected (μ, σ²)", "MLE of (μ, σ²)"] : ["Selected (μ, σ²)"], range: showMLE ? [mvcolors[1], mvcolors[2]] : [mvcolors[1]]}})}

<div style="font-size: 13px; line-height: 1; color: var(--theme-foreground-muted); margin: 0.25rem 0 -12px;">↑ ${tex`\sigma^2`}</div>

```js
Plot.plot({
  width: Math.min(440, width),
  height: Math.min(380, width),
  style: {fontSize: "13px"},
  x: {label: null, domain: muDomain},
  y: {label: null, domain: sigma2Domain},
  marks: [
    Plot.frame(),
    Plot.contour(null, {
      x1: muDomain[0],
      x2: muDomain[1],
      y1: sigma2Domain[0],
      y2: sigma2Domain[1],
      value: rightFn,
      stroke: mvcolors[0],
      strokeWidth: 2,
      thresholds: contourLevels
    }),
    Plot.dot([{x: mu, y: sigma2}], {x: "x", y: "y", fill: mvcolors[1], r: 5}),
    valueText(mu, sigma2, mvcolors[1]),
    ...(showMLE ? [
      Plot.dot([{x: muMLE, y: sigma2MLE}], {x: "x", y: "y", fill: mvcolors[2], r: 5}),
      valueText(muMLE, sigma2MLE, mvcolors[2])
    ] : [])
  ]
})
```

<div style="text-align: right; font-size: 13px; line-height: 1; margin-top: -12px; color: var(--theme-foreground-muted);">${tex`\mu`} →</div>

  </div>
</div>

</div>

<style>

/* Same label width for the data generating and selected parameter sliders so their number boxes line up */
.card .data-sliders form[class="inputs-3a86ea"] > label {
  width: 2.2rem;
  margin-right: 0.5rem;
}

form.inputs-3a86ea-checkbox {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.6rem 1rem;
}

form.inputs-3a86ea-checkbox > div {
  display: contents;
}

form.inputs-3a86ea-checkbox label {
  display: flex;
  flex-direction: row-reverse;
  align-items: center;
  justify-content: flex-end;
  gap: 0.4em;
}

form.inputs-3a86ea-toggle label {
  width: auto;
}

.card .observablehq--block:empty {
  display: none;
}

.card form[class="inputs-3a86ea"] > label {
  width: auto;
  margin-right: 1rem;
}

.card form[class="inputs-3a86ea"] input[type="number"] {
  width: 3.5rem;
  flex: none;
}

.card > p:last-of-type {
  margin-bottom: 0;
}

.card form.inputs-3a86ea:has(> button) {
  width: auto;
}

.card form.inputs-3a86ea > button {
  appearance: none;
  background: var(--theme-background);
  border: solid 1px var(--theme-foreground-faintest);
  border-radius: 0.375rem;
  padding: 0.35em 0.7em;
  color: var(--theme-foreground);
  font: inherit;
  font-size: 0.9em;
  line-height: 1.3;
  white-space: normal;
  text-align: center;
  cursor: pointer;
}

.card form.inputs-3a86ea > button:hover {
  border-color: var(--theme-foreground-muted);
}

.card form.inputs-3a86ea > button:active {
  background: var(--theme-foreground-faintest);
}

.card form.inputs-3a86ea > button:focus-visible {
  outline: 2px solid var(--theme-foreground-focus);
  outline-offset: 1px;
}

</style>
