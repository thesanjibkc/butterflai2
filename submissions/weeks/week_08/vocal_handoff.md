```
HANDOFF
turns: 15
learns by: analogy (everyday pictures: race and shortcut, car with dials, exam and answer key); one idea at a time; multiple-choice frames when stuck
domain: point processes | level: 2 | milestone: 4 not yet | anchor: superposition
superposition | claim: no | prior: none | end: unused | no quote
other deployed: mark, ground process, self-exciting process, Hawkes process, history, time reversibility, emission function, intensity surface
other open: marked point process, mark distribution, unpredictable marks, circular density, von Mises distribution, wrapped Cauchy distribution, nats per event, arrow of time, shared cause, conditional intensity, Cox process, branching ratio, triggering kernel, second-order statistic, marginal intensity, density, intensity, observation window, softplus floor, equator boundary, thinning, closed form for c

domain: statistical inference | level: 2 | milestone: 4 not yet | anchor: test set
test set | claim: no | prior: none | end: introduced | no quote
pre-registration | claim: no | prior: none | end: unused | no quote
other deployed: selection function, randomization null, visibility window, ablation, generalization, NLL, standard error of the paired differences, latent variable, gauge freedom, partial pooling, leave-one-cycle-out cross-validation, held-out log-likelihood, quadrature mesh
other open: bandwidth selection, baseline, degeneracy, bracket, decompose, time lag, ratio vs chance, nested model, data leakage, overfitting, base model, metric gaming, leaderboard, model selection, held-out score, tie, candidate, parsimony, identifiable, flat direction, gauge choice, resolution floor, control

domain: solar cycle physics | level: 2 | milestone: 3 not yet | anchor: butterfly diagram
other deployed: Carrington longitude, central meridian distance, sunspot lifetime, hemispheric asymmetry, buoyancy threshold, drift track, belt width, wing
other open: active longitude, advection, giant cell convection, limb, active nest, identity policy, far-side passage, solar rotation period, Waldmeier effect, butterfly diagram, time profile, gate, fade width, latitude profile, amplitude, flux tube, Zeeman effect, hemicycle

domain: machine learning | level: 2 | milestone: 3 not yet | anchor: hybrid model
hybrid model | claim: no | prior: none | end: introduced | no quote
Fourier features | claim: no | prior: none | end: unused | no quote
generative model | claim: no | prior: none | end: introduced | no quote
synthetic data | claim: no | prior: none | end: unused | no quote
other deployed: feature engineering (claimed), neural field, initialization, functional form, universal approximator
other open: epoch, multilayer perceptron, activation function, tensor, automatic differentiation, gradient descent, Adam optimizer, learning rate, conditioning, FiLM, validation set, warm start, training loss, in-sample score, concatenation, capacity, optimizer
```

## My predictions (Week 8, `08a_train`, made in the tutor session before implementing or running anything)

1. **§3 my brought knob (REQUIRED OUTPUT 1b):** stage `optimizer`, new value: a plain fixed-step
   gradient descent in place of Adam. Expected sign: **better** (a lower held-out NLL than the reference).
   In my words: "I think new setting will make it better because og optimizers".
2. **§3 which level wins (REQUIRED OUTPUT 1a):** **L2 `cond`**, with the previous cycle's strength added
   (`amp_hemi_prev`). Size: **medium, 0.5 to 2 nats per hemicycle-year** better than the reference.
   In my words: "I think prior condition. III".
3. **§7 the alignment leak (REQUIRED OUTPUT 2):** a clock fitted on all the data, the held-out cycle
   included, will flatter the held-out score by **2 to 5 nats per hemicycle-year**. That puts it between the
   Week 4 protocol violation (1.94) and Week 5's stopping leak (4.57).

The third required prediction belongs to the `08b_evaluate` session, before the reveal.
