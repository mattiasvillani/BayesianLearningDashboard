---
title: Beta model for proportions
toc: false
---

# Posterior approximation — Beta model for proportions

```js
import * as math from "npm:mathjs";
import {notebookLink} from "../components/notebookLink.js";
import {themeColor, digamma, trigamma} from "../components/functionLibrary.js";
import {createFreezeState, resolveDomain} from "../components/freezeAxis.js";
```

```js
const frozenStateAlpha = createFreezeState();
const frozenStateBeta = createFreezeState();
```

```js
const rng = d3.randomLcg(20240930 + regenerate);
const gammaAlpha = d3.randomGamma.source(rng)(alphaDgp);
const gammaBeta = d3.randomGamma.source(rng)(betaDgp);
// Beta(α, β) draw as a ratio of two independent Gamma draws
const fullData = Array.from({length: 1000}, () => {
  const g1 = gammaAlpha();
  const g2 = gammaBeta();
  return g1 / (g1 + g2);
});
```

<div class="grid grid-cols-2" style="align-items: start;">

<div style="display: flex; flex-direction: column; gap: 1rem;">

<div class="card" style="margin: 0;">

**Model**<br>
${tex`X_1,\ldots,X_n \overset{\mathrm{iid}}{\sim} \mathrm{Beta}(\alpha,\beta)`}

**Likelihood**

${tex.block`\begin{aligned} p(\boldsymbol{x} \mid \alpha,\beta) &= \prod_{i=1}^n \frac{x_i^{\alpha -1}(1-x_i)^{\beta -1}}{\mathrm{B}(\alpha,\beta)} \\ &= \frac{1}{\mathrm{B}(\alpha,\beta)^n} \Big(\prod_{i=1}^n x_i\Big)^{\alpha -1}\Big(\prod_{i=1}^n (1-x_i)\Big)^{\beta -1} \end{aligned}`}

**Log-likelihood**

${tex.block`\begin{aligned} \ell(\alpha,\beta) &= -n \log \mathrm{B}(\alpha,\beta) + (\alpha - 1)\sum_{i=1}^n \log x_i \\ &\quad + (\beta -1)\sum_{i=1}^n \log(1-x_i) \end{aligned}`}

</div>

<div class="card" style="margin: 0;">

**Normal posterior approximation**<br>
With a flat prior ${tex`p(\alpha,\beta)\propto \text{constant}`}, we approximate the posterior by

${tex.block`\alpha,\beta \mid x_1,\ldots,x_n \ \overset{\text{approx}}{\sim}\ \mathrm{N}(\boldsymbol{\mu}, \boldsymbol{\Sigma})`}

where ${tex`\boldsymbol{\mu} = (\tilde\alpha,\tilde\beta)^\top`} is the posterior mode and ${tex`\boldsymbol{\Sigma} =-\boldsymbol{H}^{-1}`}, with ${tex`\boldsymbol{H}`} the Hessian of the log posterior evaluated at the mode.

</div>

<div class="card" style="margin: 0;">

<b>${html`Data generating process: ${tex`\mathrm{Beta}(\alpha^\star,\beta^\star)`}`}</b>
<div style="display: flex; align-items: center; gap: 1rem;">
<div class="data-sliders" style="flex: 1; min-width: 0;">
${nInput}
${alphaDgpInput}
${betaDgpInput}
</div>
${regenerateInput}
</div>

```js
// n = 1 gives zero sample variance, and then the likelihood has no maximum
const nInput = Inputs.range([2, 1000], {value: 50, step: 1, label: tex`n`});
const n = view(nInput);
```

```js
const alphaDgpInput = Inputs.range([0.1, 30], {value: 10, step: 0.1, label: tex`\alpha^\star`});
const alphaDgp = view(alphaDgpInput);
```

```js
const betaDgpInput = Inputs.range([0.1, 30], {value: 10, step: 0.1, label: tex`\beta^\star`});
const betaDgp = view(betaDgpInput);
```

```js
const freezeInput = Inputs.toggle({label: "Freeze axes", value: true});
const freezeAxes = view(freezeInput);
```

```js
const regenerateInput = Inputs.button(html`Simulate<br>new dataset`);
const regenerate = view(regenerateInput);
```

</div>

</div>

<div class="card">

```js
const data = fullData.slice(0, n);
const sumlogx = d3.sum(data, (x) => Math.log(x));
const sumlog1minusx = d3.sum(data, (x) => Math.log(1 - x));
const logBeta = (a, b) => math.lgamma(a) + math.lgamma(b) - math.lgamma(a + b);
function loglik(a, b) {
  return -n * logBeta(a, b) + (a - 1) * sumlogx + (b - 1) * sumlog1minusx;
}
function gradient(a, b) {
  return [
    -n * (digamma(a) - digamma(a + b)) + sumlogx,
    -n * (digamma(b) - digamma(a + b)) + sumlog1minusx
  ];
}
function hessian(a, b) {
  const tab = trigamma(a + b);
  return [[-n * (trigamma(a) - tab), n * tab], [n * tab, -n * (trigamma(b) - tab)]];
}

// Posterior mode (= MLE under the flat prior) by Newton's method, started at the method of
// moments estimate. The log-likelihood is concave, so step halving (to stay in α, β > 0 and
// never decrease ℓ) is all the safeguarding needed
const xbar = d3.mean(data);
const s2 = d3.variance(data);
const momFactor = Math.max(xbar * (1 - xbar) / s2 - 1, 0.1);
let mode = [xbar * momFactor, (1 - xbar) * momFactor];
for (let iter = 0; iter < 100; iter++) {
  const step = math.multiply(math.inv(hessian(...mode)), gradient(...mode));
  let t = 1;
  let proposal = [mode[0] - step[0], mode[1] - step[1]];
  while ((proposal[0] <= 0 || proposal[1] <= 0 || loglik(...proposal) < loglik(...mode)) && t > 1e-10) {
    t /= 2;
    proposal = [mode[0] - t * step[0], mode[1] - t * step[1]];
  }
  const change = Math.abs(proposal[0] - mode[0]) + Math.abs(proposal[1] - mode[1]);
  mode = proposal;
  if (change < 1e-10 * (mode[0] + mode[1])) break;
}
const Sigma = math.inv(math.multiply(-1, hessian(...mode)));
const sdAlpha = Math.sqrt(Sigma[0][0]);
const sdBeta = Math.sqrt(Sigma[1][1]);
const corr = Sigma[0][1] / (sdAlpha * sdBeta);
const fmt = (x) => x.toPrecision(3);
```

**Gradient** of the log-likelihood

${tex.block`\begin{pmatrix} \frac{\partial \ell}{\partial \alpha} \\[4pt] \frac{\partial \ell}{\partial \beta} \end{pmatrix} = \begin{pmatrix} -n\big(\psi^{(0)}(\alpha) - \psi^{(0)}(\alpha + \beta)\big) + \sum_{i=1}^n \log x_i \\ -n\big(\psi^{(0)}(\beta) - \psi^{(0)}(\alpha + \beta)\big) + \sum_{i=1}^n \log (1-x_i) \end{pmatrix}`}

where ${tex`\psi^{(k)}(z):=\frac{\partial^{k+1}}{\partial z^{k+1}}\log\Gamma(z)`} is the [polygamma](https://en.wikipedia.org/wiki/Polygamma_function) function of order ${tex`k`}.

**Hessian** matrix

${tex.block`\boldsymbol{H} = -n\begin{pmatrix} \psi^{(1)}(\alpha) - \psi^{(1)}(\alpha + \beta) & -\psi^{(1)}(\alpha + \beta)\\ -\psi^{(1)}(\alpha + \beta) & \psi^{(1)}(\beta) - \psi^{(1)}(\alpha + \beta) \end{pmatrix}`}

**Normal approximation for the simulated data**

${tex.block`\boldsymbol{\mu} = \begin{pmatrix} ${fmt(mode[0])} \\ ${fmt(mode[1])} \end{pmatrix}, \quad \boldsymbol{\Sigma} = \begin{pmatrix} ${fmt(Sigma[0][0])} & ${fmt(Sigma[0][1])} \\ ${fmt(Sigma[1][0])} & ${fmt(Sigma[1][1])} \end{pmatrix}`}

${tex.block`\text{sd}(\alpha) = ${fmt(sdAlpha)}, \quad \text{sd}(\beta) = ${fmt(sdBeta)}, \quad \text{corr}(\alpha,\beta) = ${corr.toFixed(3)}`}

</div>

</div>

<div class="card" style="margin-top: 1rem;">

```js
void dark; // re-resolve these on every light/dark toggle, not just on first render
const background = themeColor("--theme-background-a", "#ffffff");
const truePostColor = themeColor("--mv-color-0", "#6C8EBF");
const approxColor = themeColor("--mv-color-2", "#780000");
```

```js
// ±4 posterior standard deviations around the mode, unless the axes are frozen
const alphaDomainDynamic = [Math.max(0, mode[0] - 4 * sdAlpha), mode[0] + 4 * sdAlpha];
const betaDomainDynamic = [Math.max(0, mode[1] - 4 * sdBeta), mode[1] + 4 * sdBeta];
const alphaDomain = resolveDomain(frozenStateAlpha, freezeAxes, alphaDomainDynamic);
const betaDomain = resolveDomain(frozenStateBeta, freezeAxes, betaDomainDynamic);
// The true posterior is normalized numerically over the ±4 sd region (not the plotted one,
// which may miss most of the posterior when the axes are frozen)
const ngrid = 100;
const [a0, a1] = alphaDomainDynamic;
const [b0, b1] = betaDomainDynamic;
const cellArea = ((a1 - a0) / ngrid) * ((b1 - b0) / ngrid);
const gridAlpha = d3.range(ngrid).map((i) => a0 + (i + 0.5) * (a1 - a0) / ngrid);
const gridBeta = d3.range(ngrid).map((j) => b0 + (j + 0.5) * (b1 - b0) / ngrid);
const loglikMax = loglik(...mode);
const normConst = cellArea * d3.sum(gridAlpha, (a) => d3.sum(gridBeta, (b) => (a > 0 && b > 0 ? Math.exp(loglik(a, b) - loglikMax) : 0)));
function truePosterior(a, b) {
  return a > 0 && b > 0 ? Math.exp(loglik(a, b) - loglikMax) / normConst : 0;
}
const SigmaInv = math.inv(Sigma);
const detSigma = math.det(Sigma);
function normalApprox(a, b) {
  const d = [a - mode[0], b - mode[1]];
  const quad = d[0] * (SigmaInv[0][0] * d[0] + SigmaInv[0][1] * d[1]) + d[1] * (SigmaInv[1][0] * d[0] + SigmaInv[1][1] * d[1]);
  return Math.exp(-0.5 * quad) / (2 * Math.PI * Math.sqrt(detSigma));
}
const maxDensity = Math.max(truePosterior(...mode), normalApprox(...mode));
const thresholds = d3.range(1, 10).map((k) => (k / 10) * maxDensity);
const plotSize = Math.min(420, Math.max(260, (width - 80) / 2));

function densityPlot(density, color) {
  return Plot.plot({
    width: plotSize,
    height: plotSize,
    style: {fontSize: "13px"},
    x: {label: "α", domain: alphaDomain},
    y: {label: "β", domain: betaDomain},
    color: {type: "linear", domain: [0, maxDensity], range: [background, color], legend: true, label: "density", width: 240},
    marks: [
      Plot.contour(null, {
        x1: alphaDomain[0], x2: alphaDomain[1], y1: betaDomain[0], y2: betaDomain[1],
        value: density, thresholds, fill: "value", stroke: "currentColor", strokeOpacity: 0.5
      }),
      Plot.dot([{x: alphaDgp, y: betaDgp}], {x: "x", y: "y", symbol: "cross", r: 6, stroke: "currentColor", strokeWidth: 2}),
      Plot.frame()
    ]
  });
}
```

<div style="display: flex; gap: 1rem; flex-wrap: wrap;">
  <div class="approx-plot">
    <div class="approx-title" style="color: var(--mv-color-0);">True posterior</div>
    ${densityPlot(truePosterior, truePostColor)}
  </div>
  <div class="approx-plot">
    <div class="approx-title" style="color: var(--mv-color-2);">Normal approximation</div>
    ${densityPlot(normalApprox, approxColor)}
  </div>
</div>

<div class="freeze-toggle">${freezeInput}</div>

<div class="approx-note">The cross marks the true parameters ${tex`(\alpha^\star, \beta^\star)`} that generated the data.</div>

</div>

${notebookLink("https://observablehq.com/@mattiasvillani/posterior-approximation-beta-model")}

<style>

.card .data-sliders form[class="inputs-3a86ea"] > label {
  width: 2.2rem;
  margin-right: 0.5rem;
}

form.inputs-3a86ea-toggle label {
  width: auto;
}

.card .observablehq--block:empty {
  display: none;
}

.card form[class="inputs-3a86ea"] input[type="number"] {
  width: 3.5rem;
  flex: none;
}

.card > p:last-of-type {
  margin-bottom: 0;
}

.card .katex-display {
  overflow-x: auto;
  overflow-y: hidden;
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

.approx-plot {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 260px;
}

.approx-title {
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.freeze-toggle {
  margin-top: 0.5rem;
}

.approx-note {
  font-size: 13px;
  color: var(--theme-foreground-muted);
  margin-top: 0.5rem;
}

</style>
