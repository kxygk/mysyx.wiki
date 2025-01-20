Testing this Mermaid thing (why is it called Mermaid?)

```mermaid
%%{init: {'themeVariables': { 'fontFamily': 'Monospace'}}}%%
flowchart TD
   eccen-svg-filename["**Eccen Filename**
   eccen.svg"]
    eccen-median-deg["**Eccentricity Mean**
    0.028707"]
    eccen-freqs["**Eccentricity Freqs**
    {:amplitude 0.011029
     :freq-arcs 3.31388
     :phase-deg 165.16}
    {:amplitude -0.00873
     :freq-arcs 13.6500
     :phase-deg 279.68}
    {:amplitude -0.00749
     :freq-arcs 10.5111
     :phase-deg 114.51}"]
    time-steps["**Time Steps**
    [0, 1000,  .. 800000]"]
    eccen-median-deg --> eccen-e
    eccen-freqs --> eccen-e
    time-steps --> eccen-e
    eccen-e["**Eccentricity Values**
     [[0 0.01968812738]
   [1000 0.019419534]
   [2000 0.019155396]
   [3000 0.018895549]
   ..."]
   eccen-svg-filename --> eccen-svg
    eccen-e --> eccen-svg
    eccen-svg["**Eccentricity SVG**
    *With copy written to disk*"]

   pr-eq-svg-filename["**Prec-Equi Filename**
   pr-eq.svg"]
    pr-eq-median-deg["**Prec-Equi Mean**
    0.028707"]
    pr-eq-freqs["**Prec-Equi Freqs**
    {:amplitude 0.018608
     :freq-arcs 54.6464
     :phase-deg 32.010}
    {:amplitude 0.016275
     :freq-arcs 57.7853
     :phase-deg 197.18}
    {:amplitude -0.01300
     :freq-arcs 68.2965
     :phase-deg 311.69}"]
    time-steps --> pr-eq-e
    pr-eq-median-deg --> pr-eq-e
    pr-eq-freqs --> pr-eq-e
    pr-eq-e["**Prec-Equi Values**
   [[0 -0.00842095776]
   [1000 -0.012306429]
   [2000 -0.014781059]
   [3000 -0.015640148]
   ..."]
   pr-eq-svg-filename --> pr-eq-svg
    pr-eq-e --> pr-eq-svg
    pr-eq-svg["**Prec-Equi SVG**
    *With copy written to disk*"]

    composite-filename["**Composite Filename**
    composite.svg"]
    composite-filename --> composite-plot
    eccen-e --> composite-plot
    pr-eq-e --> composite-plot
    composite-plot["**Composite Plot**
    *With copy written to disk*"]
```