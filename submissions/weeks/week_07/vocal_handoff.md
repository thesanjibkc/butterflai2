```
HANDOFF
turns: 33
learns by: example-in-context (simple, picture-first; one question at a time; multiple-choice and fill-in frames help when stuck)

domain: point processes | level: 2 | milestone: 4 not yet | anchor: circular density
marked point process | claim: no | prior: none | end: introduced | no quote
mark | claim: no | prior: none | end: deployed | "A≈ 0, past and future predict the mark equally"
mark distribution | claim: no | prior: none | end: unused | no quote
ground process | claim: no | prior: none | end: deployed | "ground process, the old scores don't change"
unpredictable marks | claim: no | prior: none | end: unused | no quote
circular density | claim: no | prior: none | end: introduced | no quote
von Mises distribution | claim: no | prior: none | end: unused | no quote
wrapped Cauchy distribution | claim: no | prior: none | end: unused | no quote
other deployed: self-exciting process, Hawkes process, history, time reversibility, emission function, intensity surface
other open: nats per event, arrow of time, shared cause, conditional intensity, Cox process, branching ratio, triggering kernel, second-order statistic (misused in week 6), marginal intensity, density, intensity, observation window, softplus floor, equator boundary, thinning, closed form for c

domain: statistical inference | level: 3 | milestone: 4 not yet | anchor: bandwidth selection
selection function | claim: no | prior: none | end: deployed | "the histogram of CMD won't comes out flat because the selection function is not uniform"
randomization null | claim: no | prior: none | end: deployed | "A randomization null shuffles the data; the fair one kept the window"
bandwidth selection | claim: no | prior: none | end: unused | no quote
other deployed: visibility window, ablation, generalization, NLL, standard error of the paired differences, latent variable, gauge freedom, partial pooling, leave-one-cycle-out cross-validation, held-out log-likelihood, quadrature mesh
other open: baseline, degeneracy, bracket, decompose, time lag, ratio vs chance, nested model, data leakage, overfitting (misused in week 6), base model, metric gaming, leaderboard, model selection, held-out score, tie, candidate, parsimony, identifiable, flat direction, gauge choice

domain: solar cycle physics | level: 2 | milestone: 3 not yet | anchor: active longitude
Carrington longitude | claim: no | prior: none | end: deployed | "Carrington longitude stays the same, CMD changes as Sun rotates"
central meridian distance | claim: no | prior: none | end: deployed | "Carrington longitude stays the same, CMD changes as Sun rotates"
active longitude | claim: no | prior: none | end: unused | no quote
advection | claim: no | prior: none | end: unused | no quote
giant cell convection | claim: no | prior: none | end: unused | no quote
other deployed: sunspot lifetime, hemispheric asymmetry, buoyancy threshold, drift track, belt width, wing
other open: limb, active nest, identity policy, far-side passage, solar rotation period, Waldmeier effect, butterfly diagram, time profile, gate, fade width, latitude profile, amplitude, flux tube, Zeeman effect, hemicycle

domain: machine learning | level: 2 | milestone: 3 not yet | anchor: epoch
other deployed: feature engineering (claimed), neural field, initialization, functional form, universal approximator
other open: epoch, multilayer perceptron, activation function, tensor, automatic differentiation, gradient descent, Adam optimizer, learning rate, conditioning, FiLM, validation set, warm start, training loss, in-sample score, concatenation
```

## My predictions (Week 7, made in the tutor session before implementing or running anything)

1. **§3 fair null:** compared with the curve against the old (uniform-longitude) null, the aperture-preserving
   null will **flatten the short lags** toward 1 and leave the longer lags about the same — because the fair
   null copies the visibility window, and the window squeezes pairs together at short lags like 0 days, when
   both groups are inside the same window.
2. **§4 the gauge:** (what the telescope is worth) ÷ (what the Sun is worth), both in nats per event,
   ≈ **0.1** — the Sun hint helps about 10× more than the telescope hint. Reason: the telescope only ever cuts
   the circle in half, while I expect the Sun's own longitude preferences to be strong stripes.
3. **§7 nesting or bookkeeping:** the "same spot, one rotation later" pairs are **mostly real nests**, not
   re-catalogued groups — a group that survives a whole far-side passage should be rare. Observable that
   would tell: group **lifetime** (how many groups live longer than ~27 days). Caveat found in the session:
   this catalogue cannot measure a lifetime longer than about two weeks, because the far side hides it and
   the identity policy splits a returning group into two records.
4. **§12 arrow of time:** **A ≈ 0** — past and future predict the mark equally (consistent with my Week 6
   time-reversibility prediction). If so, that rules out a self-exciting (Hawkes) process, but it does not
   prove a shared cause.
