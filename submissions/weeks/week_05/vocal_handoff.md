```
HANDOFF
turns: 17
learns by: example-in-context (simple, picture-first; one question at a time)

domain: machine learning | level: 2 | milestone: 2 reached | anchor: epoch
neural field | claim: yes | prior: none | end: deployed | "Gaussian as a functional form where the neural field learns the form from training"
multilayer perceptron | claim: yes | prior: none | end: unused | no quote
activation function | claim: yes | prior: none | end: unused | no quote
tensor | claim: yes | prior: none | end: unused | no quote
automatic differentiation | claim: yes | prior: none | end: unused | no quote
gradient descent | claim: yes | prior: none | end: unused | no quote
Adam optimizer | claim: yes | prior: none | end: unused | no quote
learning rate | claim: yes | prior: none | end: unused | no quote
epoch | claim: yes | prior: none | end: introduced | no quote
initialization | claim: yes | prior: none | end: deployed | "te field'd network parameters are initialized with thr normal form"
conditioning | claim: no | prior: none | end: introduced | no quote
FiLM | claim: no | prior: none | end: introduced | no quote
validation set | claim: no | prior: none | end: unused | no quote
other deployed: functional form, universal approximator
other open: warm start, training loss, in-sample score, concatenation

domain: point processes | level: 2 | milestone: 2 reached | anchor: marginal intensity
other deployed: emission function, intensity surface
other open: marginal intensity (near-miss: called a KDE density an intensity), density, intensity, observation window, softplus floor, equator boundary, thinning, closed form for c

domain: statistical inference | level: 2 | milestone: 2 reached | anchor: metric gaming
other deployed: ablation, generalization, overfitting, NLL, standard error of the paired differences, latent variable, gauge freedom, partial pooling, leave-one-cycle-out cross-validation, held-out log-likelihood, quadrature mesh
other open: metric gaming, leaderboard, model selection, held-out score, tie, candidate, parsimony, nested, identifiable, flat direction, gauge choice

domain: solar cycle physics | level: 2 | milestone: 2 reached | anchor: Waldmeier effect
Waldmeier effect | claim: no | prior: none | end: unused | no quote
other deployed: hemispheric asymmetry, buoyancy threshold, drift track, belt width, wing
other open: butterfly diagram, time profile, gate, fade width, latitude profile, amplitude, flux tube, Zeeman effect, hemicycle
```

## My predictions (Week 5, before implementing)

1. In-sample, the neural field beats the Week 3 belt, because it is more flexible.
2. Held-out, the neural field beats the Week 3 belt, because the warm start prevents overfitting.
3. Held-out, the unconditioned network wins among the conditioning variants.
4. Stopping on the scored wing's best epoch buys less than 0.279 nats.
