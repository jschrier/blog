---
title: "Simulated Electrochemistry, part 7: Using NDSolve"
date: 2026-12-23
tags: chemistry mathematica science teaching electrochem chiguiro
---

Our [past electrochemical simulations](https://jschrier.github.io/blog/tag/electrochem) have focused on Monte Carlo methods, which are admittedly not the typical way that people go about performing calculations.  A more standard way is to solve the differential equations numerically; fortunately, **Mathematica’s** **[NDSolve](https://reference.wolfram.com/language/ref/NDSolve.html)**  **is up to the task of simulating chronoamperometry and linear and cyclic voltammetry experiments...**

Our task will be largely to reproduce the basic simulations from the [first tutorial]({{ site.baseurl }}{% post_url 2026-08-01-Simulated-Electrochemistry %}). We will begin by defining some experimental constants, chosen somewhat arbitrarily and a gratuitous [chiguiro](https://jschrier.github.io/blog/tag/chiguiro) image illustrating our intended comparison between differential equation and Monte Carlo solving:

```mathematica
params = <|
     "DiffusionConstant" -> Quantity[10^-5, "Centimeters"^2/"Seconds"],
     "BulkConcentration" -> Quantity[10^-3, "Molar"], (* 1 mM = 1 mol/m^3 *)
     "MaxTime" -> Quantity[60, "Seconds"], 
     "ElectrodeArea" -> Quantity[0.1, "Centimeters"^2], 
     "n" -> 1, (*1 electron / reaction *)
     "F" -> Quantity[1, "FaradayConstant"] 
    |> // UnitConvert; (*converts to MKS *)
AppendTo[params, "ChargeUnit" -> UnitConvert[ params["n"]*params["F"]*params["ElectrodeArea"]*params["DiffusionConstant"]*Quantity[1, "Moles"/"Meters"^4] ]];
```

```mathematica
ImageSynthesize["A photorealistic capybaras reading a differential equation textbook, next to another capybara who is spinning a roulette wheel"]
```

![1l69ocxljf6bb](/blog/images/2026/12/23/1l69ocxljf6bb.png)

## Chronoamperometry

[NDSolveValue](https://reference.wolfram.com/language/ref/NDSolveValue.html) is a convenience function which extracts the solution from [NDSolve](https://reference.wolfram.com/language/ref/NDSolve.html). For chronoamperometry, we need the standard diffusion equation, and specify an initial condition (uniform concentration), and boundary conditions: at *x = 0* we assume the electrode is at a potential such that our molecule reacts (thus the concentration becomes zero), and at large *x* (sufficiently far away), we take advantage of the exponential fall off of the diffusion equation and assume that our concentration is replenished by the bulk.  In our Monte Carlo simulation we were satisfied with `6 Sqrt[D t]` as that large *x*  (far-field) boundary; here we will extend that further because the calculation is so cheap to perform:

```mathematica
Clear[c, x, t, d] 
 
conc = With[
    {d0 = QuantityMagnitude@params["DiffusionConstant"], 
     c0 = QuantityMagnitude@params["BulkConcentration"], 
     tMax = QuantityMagnitude@params["MaxTime"]}, 
    {xMax = 10. Sqrt[d0*tMax]}, (* sufficiently far away *)
    
    NDSolveValue[
      { D[c[t, x], t] == d0* D[c[t, x], {x, 2}],  (* diffusion equation *)
        c[0, x] == c0 * Boole[x > 0],             (* boundary conditions *)
        c[t, 0] == 0, 
         c[t, xMax] == c0}, 
      c, {t, 0, tMax}, {x, 0, xMax}]] 
 
Plot[
  {conc[0, x], conc[10, x], conc[60, x]}, {x, 0, 2*10^-3}, 
  PlotLegends -> {"t=0", "t=10 s", "t=60 s"}, 
  PlotRange -> All, AxesLabel -> {"m", "mM"}]

```

![1abpa0sdjmih5](/blog/images/2026/12/23/1abpa0sdjmih5.png)

![0uic1dfxjejws](/blog/images/2026/12/23/0uic1dfxjejws.png)

Observe the unphysical behavior at time t=0.  We expected a uniform concentration up to the boundary (which is absent) and furthermore, what about that wiggle?  These are mathematical artifacts from the discontinuous boundary conditions imposed at *t=0*.  We can remove them by introducing a finer discretization of the solver; the only modification in the code below is to add the `Method ->` option to `NDSolveValue`:

```mathematica
conc = With[
    {d0 = QuantityMagnitude@ params["DiffusionConstant"], 
     c0 = QuantityMagnitude@ params["BulkConcentration"], 
     tMax = QuantityMagnitude@ params["MaxTime"]}, 
    {xMax = 10. Sqrt[d0*tMax]}, 
    
    NDSolveValue[
      { D[c[t, x], t] == d0* D[c[t, x], {x, 2}], 
        c[0, x] == c0 * Boole[x > 0], 
        c[t, 0] == 0, 
         c[t, xMax] == c0}, 
      c, {t, 0, tMax}, {x, 0, xMax}, 
     Method -> {"MethodOfLines", "SpatialDiscretization" -> {"TensorProductGrid",   
                   "MinPoints" -> 200}}]] (*<---*) 
 
Plot[
  {conc[0, x], conc[10, x], conc[60, x]}, {x, 0, 2*10^-3}, 
  PlotLegends -> {"t=0", "t=10 s", "t=60 s"}, 
  PlotRange -> All, AxesLabel -> {"m", "mM"}]
```

![1t0098rh77owu](/blog/images/2026/12/23/1t0098rh77owu.png)

![0bg5qjm17m2jx](/blog/images/2026/12/23/0bg5qjm17m2jx.png)

While there is still an (unfortunately inevitable) little wiggle for the *t=0* curve near the *x=0* electrode boundary, we have mostly solved the problem through brute force.

Now to compute the current, which is proportional to  *dC/dx* at the boundary.  I want to be a good IUPAC player, so I will assume that this is a reduced species becoming oxidized, so that the current has a positive sign here.  When evaluating derivatives at some value, use of the operator form [Derivative](http://reference.wolfram.com/language/ref/Derivative.html) seems a bit more convenient than the functional form [D](http://reference.wolfram.com/language/ref/D.html), so I have used that here (and indeed, we shall use it later in our voltammetry treatment).

```mathematica
Plot[
  params["ChargeUnit"]* Derivative[0, 1][conc][t, 0], {t, 0, 10},
  AxesLabel -> {"t (s)", "Current (A)"}, PlotRange -> All]
```

![154go24qadu8c](/blog/images/2026/12/23/154go24qadu8c.png)

*As an aside, for these notional parameters, the unit is very close to 1 nA, should you wish to leave it out.*

This appears to correctly capture the exponential decay predicted by the [Cottrell equation](https://en.wikipedia.org/wiki/Cottrell_equation) and seen in [our previous Monte Carlo simulations]({{ site.baseurl }}{% post_url 2026-08-01-Simulated-Electrochemistry %}#chronoamperometric-simulation) which we can confirm by overlaying a `Sqrt[1/t]` line as a guide to the eye:

```mathematica
LogLogPlot[
  {params["ChargeUnit"]* Derivative[0, 1][conc][t, 0], 17*10^-6  Sqrt[1/t]}, {t, 0., 10},
  AxesLabel -> {"t (s)", "Current (A)"}, PlotRange -> All,
  PlotStyle -> {Automatic, Dotted}]
```

![0l3so1u8o2urr](/blog/images/2026/12/23/0l3so1u8o2urr.png)

The wiggle at the early time of course messes up the derivative at x=0, leading to a deviation, but otherwise this works fine.  

### Aside: What about the Finite Element Solver?

[NDSolve](http://reference.wolfram.com/language/ref/NDSolve.html) hides a lot of methodological tricks under the hood; one of them is an underlying [Finite Element solver.](http://reference.wolfram.com/language/FEMDocumentation/tutorial/SolvingPDEwithFEM.html)  Certain convenience functions, like [DiffusionPDETerm](http://reference.wolfram.com/language/ref/DiffusionPDETerm.html) and [DirichletCondition](http://reference.wolfram.com/language/ref/DirichletCondition.html), turn this on automatically:

```mathematica
Clear[c, t, x] 
 
conc = With[
   {d0 = QuantityMagnitude@ params["DiffusionConstant"], 
    c0 = QuantityMagnitude@ params["BulkConcentration"], 
    tMax = QuantityMagnitude@ params["MaxTime"]}, 
   {xMax = 10. Sqrt[d0*tMax]}, 
   
   NDSolveValue[
     {D[c[t, x], t] + DiffusionPDETerm[{c[t, x], {x}}, d0] == 0, (* alternatively: D[c[t,x],t]==d0* D[c[t,x],{x,2}]  *)
     c[0, x] == c0 , 
     DirichletCondition[c[t, x] == 0, x == 0],                   (*alternatively: c[t,0]==0 *)
     DirichletCondition[c[t, x] == c0, x == xMax]},              (*alternatively: c[t,xMax]==c0 *)
     c, {t, 0, tMax}, {x, 0, xMax}]]
```

![1d9iesfqp6614](/blog/images/2026/12/23/1d9iesfqp6614.png)

Prima facie, it appears that this solves our wiggle problem near the electrode! 

```mathematica
Plot[
  {conc[0, x], conc[10, x], conc[60, x]}, 
  {x, 0, 2*10^-3}, 
  PlotLegends -> {"t=0", "t=10 s", "t=60 s"}, 
  PlotRange -> All, 
  AxesLabel -> {"m", "mM"}]
```

![1oje9449nnnfl](/blog/images/2026/12/23/1oje9449nnnfl.png)

But the current has a finite rise time, which takes about a couple seconds to reach the peak:

```mathematica
Plot[
  params["ChargeUnit"]* Derivative[0, 1][conc][t, 0], {t, 0, 60},
  AxesLabel -> {"t (s)", "Current (A)"}, PlotRange -> All]
```

![0qrq1a4nj6x0a](/blog/images/2026/12/23/0qrq1a4nj6x0a.png)

This complicates things a bit, but if we look from after this peak, we roughly recover the correct scaling behavior:

```mathematica
LogLogPlot[
  {params["ChargeUnit"]* Derivative[0, 1][conc][t, 0], 17*10^-6   Sqrt[1/t]}, {t, 2, 60},
  AxesLabel -> {"t (s)", "Current (A)"}, PlotRange -> All,
  PlotStyle -> {Automatic, Dotted}]
```

![03me0i0ewlmaf](/blog/images/2026/12/23/03me0i0ewlmaf.png)

## Linear Sweep Voltammetry

**WARNING:**  In v15.0, the finite element method framework (which is automatically invoked when you specify Dirichlet conditions and Diffusion terms) cannot handle cross-coupled fluxes (if you try to set it up as such, you get a warning.)  

**SO, WITH THAT BEING SAID...** We shall just pursue this using the other methods.

As in our previous study, we will consider a non-dimensionalized applied potential (i.e., setting the redox potential of our species to be our zero, and working in units of *nF/RT*.)   We start with a linear ramp going from 10 pseudovolts (i.e., 10 nF/RT) and ramping down to -10 pseudovolts linearly over the courses of our 60 second experiment.    As for initial conditions, we start with all species initially oxidized (with the same initial conditions as above), with uniform concentration, and use our favorite Boltzmann’s law to determine the equilibrium at the electrode (aka the Nernst boundary condition), along with the necessary flux boundary condition.  A small trick is that we specify the initial conditions at equilibrium to avoid a discontinuity.

```mathematica
(* define the applied voltage *)
v[t_] := 10. - t/3. 
   
{concOx, concR} = With[
  {d0 = QuantityMagnitude@params["DiffusionConstant"], 
   c0 = QuantityMagnitude@params["BulkConcentration"], 
   tMax = QuantityMagnitude@params["MaxTime"]}, 
  {xMax = 10. Sqrt[d0*tMax]}, 
  NDSolveValue[{
    D[cOx[t, x], t] == d0* D[cOx[t, x], {x, 2}], (* diffusion terms *)
    D[cRed[t, x], t] == d0* D[cRed[t, x], {x, 2}], 
    cOx[0, x] == c0/(1 + Exp[-v[0]]),            (* start at equilibrium at electrode to avoid inconsistency *)
    cRed[0, x] == c0/(1 + Exp[v[0]]), 
    cOx[t, 0] == Exp[v[t]] cRed[t, 0],           (* Nernst equilibrium *)
    d0*Derivative[0, 1][cOx][t, 0] + d0*Derivative[0, 1][cRed][t, 0] == 0, (* flux condition at boundary *)
    cOx[t, xMax] == c0,                          (* usual far field conditions *)
    cRed[t, xMax] == 0}, 
    {cOx, cRed}, {t, 0, tMax}, {x, 0, xMax}]]

```

![1qw55z8gz07nb](/blog/images/2026/12/23/1qw55z8gz07nb.png)

This gives us *two* functions, and as before, we can see how the current behaves as a function of time (just working in arbitrary units here, but keeping to the IUPAC convention): 

```mathematica
GraphicsRow@
  {Plot[ v[t], {t, 0, 60}, AxesLabel -> {"time (s)", "nF(E-E')/RT"}], 
   Plot[ -Derivative[0, 1][concOx][t, 0], {t, 0, 60}, 
    AxesLabel -> {"t (s)", "Current (arb)"}, PlotRange -> All]}
```

![1r76g83hxg5hy](/blog/images/2026/12/23/1r76g83hxg5hy.png)

Combine the external potential and current plots together (ordinarily I would try to do this with a ParametricPlot, but for some reason it did not work, so I gave up and just generated a table of values and plotted them with `ListLinePlot`) to yield the typical visualization:

```mathematica
ListLinePlot[
  Table[{v[t], -params["ChargeUnit"]*Derivative[0, 1][concOx][t, 0]*10^6}, {t, 0, 60, 0.1}],
  Frame -> True, FrameLabel -> {"nF(E-E')/RT", "current (uA)"},
  Epilog -> {Red, Thick, Arrow[{ {9, -0.5}, {7.5, -0.5}}]}]
```

![1w7uq9ypr5nnp](/blog/images/2026/12/23/1w7uq9ypr5nnp.png)

We can of course also pull out the concentrations as a function of distance from the electrode at x=0 for both species by working with the returned [InterpolatingFunction](http://reference.wolfram.com/language/ref/InterpolatingFunction.html):

```mathematica
Plot[{concOx[45, x], concR[45, x]}, {x, 0, 0.002}, 
  PlotLegends -> {"oxidized", "reduced"}, 
  PlotRange -> All, 
  AxesLabel -> {"m", "mM"}]
```

![1806ls72ju1ik](/blog/images/2026/12/23/1806ls72ju1ik.png)

## Cyclic Voltammetry 

Generalization to cyclic voltammetry is simple--just redefine the potential:

```mathematica
v[t_] := TriangleWave[{-10, 10}, (t + 15)/60] 
 
Plot[v[t], {t, 0, 60}]
```

![0h4ddzuc7r5ou](/blog/images/2026/12/23/0h4ddzuc7r5ou.png)

And then just run the same code as before (pasted here to keep it together, but with no changes; obviously if you were going to do something like this in production you might define a function...): 

```mathematica
{concOx, concR} = 
    With[
     {d0 = QuantityMagnitude@params["DiffusionConstant"], 
      c0 = QuantityMagnitude@params["BulkConcentration"], 
      tMax = QuantityMagnitude@params["MaxTime"]}, 
     {xMax = 10. Sqrt[d0*tMax]}, 
     NDSolveValue[{
       D[cOx[t, x], t] == d0* D[cOx[t, x], {x, 2}], (* diffusion terms *)
       D[cRed[t, x], t] == d0* D[cRed[t, x], {x, 2}], 
       cOx[0, x] == c0/(1 + Exp[-v[0]]), (* start at equilibrium at electrode to avoid inconsistency *)
       cRed[0, x] == c0/(1 + Exp[v[0]]), 
       cOx[t, 0] == Exp[v[t]] cRed[t, 0], (* Nernst equilibrium *)
       d0*Derivative[0, 1][cOx][t, 0] + d0*Derivative[0, 1][cRed][t, 0] == 0, (* flux condition at boundary *)
       cOx[t, xMax] == c0, (*usual far field conditions *)
       cRed[t, xMax] == 0}, 
        {cOx, cRed}, {t, 0, tMax}, {x, 0, xMax}]]; 
 
ListLinePlot[
  Table[{v[t], - params["ChargeUnit"]*Derivative[0, 1][concOx][t, 0]*10^6}, {t, 0, 60, 0.1}],
  Frame -> True,
  FrameLabel -> {"nF(E-E')/RT", "current (uA)"},
  Epilog -> {Red, Thick, Arrow[{ {9, -1}, {7.5, -1}}]}]
```

![00i7c6o7ku0z5](/blog/images/2026/12/23/00i7c6o7ku0z5.png)

And in the footsteps of our [previous concentration profile simulation]({{ site.baseurl }}{% post_url 2026-09-10-Simulated-Electrochemistry,-part-6 %}), we can also watch the time evolution of the concentrations:[^animation-direction]

```mathematica
Animate[
   GraphicsRow[
    {ListLinePlot[
      Table[{v[t], -Derivative[0, 1][concOx][t, 0]/1000}, {t, 0, 60, 0.1}],
      Frame -> True, FrameLabel -> {"nF(E-E')/RT", "current (arb)"}, 
      Epilog -> {Red, PointSize[0.025], Point[{v[tt], -Derivative[0, 1][concOx][tt, 0]/1000}]}],
     
     Plot[{concOx[tt, x/1000], concR[tt, x/1000]}, {x, 0, 2}, 
      Frame -> True, PlotRange -> All, FrameLabel -> {"distance (mm)", "concentration (mM)"}]}], 
   {tt, 0, 60}] 
  (* Export["ndsolve_cv.mp4",%] *)

```

<video controls autoplay loop muted playsinline poster="/blog/images/2026/12/23/1x3zctxdnpcme.png" style="max-width: 100%; height: auto;">
  <source src="/blog/images/2026/12/23/ndsolve_cv.mp4" type="video/mp4">
  Your browser does not support embedded video. <a href="/blog/images/2026/12/23/ndsolve_cv.mp4">Download the animation</a>.
</video>

Having reproduced the standard IUPAC-style duck-plot that one expects, it is left as an exercise for the reader to reproduce some of the other behaviors studied in the Monte Carlo version, such as the [Randles–Ševčík equation]({{ site.baseurl }}{% post_url 2026-08-05-Simulated-Electrochemistry,-part-2 %}), [chemically irreversible reactions]({{ site.baseurl }}{% post_url 2026-08-07-Simulated-Electrochemistry,-part-3:-Irreversible-CV %}), or [anodic stripping]({{ site.baseurl }}{% post_url 2026-08-10-Simulated-Electrochemistry,-part-4:-Anodic-Stripping-Voltammetry %}).   In future work, we might consider implementing the finite difference method from scratch, but for now this is a good place to stop.

```mathematica
ImageSynthesize["A capybara and a duck, reading an electrochemistry textbook together"]
```

![1u7edvd9q9mlq](/blog/images/2026/12/23/1u7edvd9q9mlq.png)

```mathematica
ToJekyll["Simulated Electrochemistry, part 7: Using NDSolve", "chemistry mathematica science teaching electrochem chiguiro"]
```

## Simulated Electrochemistry

- **Part 1:** [Monte Carlo Simulation of Diffusion, Chronoamperometry, Linear & Cyclic Voltammetry]({{ site.baseurl }}{% post_url 2026-08-01-Simulated-Electrochemistry %})
- **Part 2:** [Reproducing the Randles–Ševčík Relation]({{ site.baseurl }}{% post_url 2026-08-05-Simulated-Electrochemistry,-part-2 %})
- **Part 3:** [Irreversible Cyclic Voltammetry and Quantification]({{ site.baseurl }}{% post_url 2026-08-07-Simulated-Electrochemistry,-part-3:-Irreversible-CV %})
- **Part 4:** [Anodic Stripping Voltammetry]({{ site.baseurl }}{% post_url 2026-08-10-Simulated-Electrochemistry,-part-4:-Anodic-Stripping-Voltammetry %})
- **Part 5:** [Optimizing the Monte Carlo Simulation]({{ site.baseurl }}{% post_url 2026-08-12-Simulated-Electrochemistry,-part-5 %})
- **Part 6:** [Concentration Profiles During Cyclic Voltammetry]({{ site.baseurl }}{% post_url 2026-09-10-Simulated-Electrochemistry,-part-6 %})
- **Part 7:** Using NDSolve — *this post*

[^animation-direction]: The exported MP4 in the browser loops forward and backward, while the notebook animation plays forward. To explicitly set forward playback in Wolfram, add [`AnimationDirection -> Forward`](https://reference.wolfram.com/language/ref/AnimationDirection.html) to `Animate` before exporting. If the MP4 still includes a backward pass, export a list of frames sampled in increasing order of `tt` from 0 to 60. The browser will replay that forward pass from the beginning.
