```
HANDOFF
turns: 10
learns by: example-in-context (simple, picture-first; one question at a time)

domain: point processes | level: 2 | milestone: 4 not yet | anchor: conditional intensity
conditional intensity | claim: no | prior: none | end: introduced | no quote
history | claim: yes | prior: none | end: deployed | "Definately adding history will beat no hostoty  with a real difference"
self-exciting process | claim: no | prior: none | end: unused | no quote
Hawkes process | claim: no | prior: none | end: unused | no quote
Cox process | claim: no | prior: none | end: unused | no quote
branching ratio | claim: no | prior: none | end: unused | no quote
triggering kernel | claim: no | prior: none | end: unused | no quote
time reversibility | claim: no | prior: none | end: deployed | "I think the process has time reversibility."
other deployed: emission function, intensity surface
other open: second-order statistic (misused: said it can separate hot spots from jostling), marginal intensity, density, intensity, observation window, softplus floor, equator boundary, thinning, closed form for c

domain: statistical inference | level: 2 | milestone: 3 not yet | anchor: data leakage
nested model | claim: yes | prior: none | end: introduced | no quote
data leakage | claim: yes | prior: none | end: introduced | no quote
degeneracy | claim: no | prior: none | end: introduced | no quote
other deployed: ablation, generalization, NLL, standard error of the paired differences, latent variable, gauge freedom, partial pooling, leave-one-cycle-out cross-validation, held-out log-likelihood, quadrature mesh
other open: overfitting (misused this session: used for the <= leak, which is data leakage), base model, metric gaming, leaderboard, model selection, held-out score, tie, candidate, parsimony, identifiable, flat direction, gauge choice

domain: solar cycle physics | level: 2 | milestone: 3 not yet | anchor: none
active nest | claim: no | prior: none | end: unused | no quote
solar rotation period | claim: no | prior: none | end: unused | no quote
other deployed: hemispheric asymmetry, buoyancy threshold, drift track, belt width, wing
other open: Waldmeier effect, butterfly diagram, time profile, gate, fade width, latitude profile, amplitude, flux tube, Zeeman effect, hemicycle

domain: machine learning | level: 2 | milestone: 3 not yet | anchor: epoch
feature engineering | claim: yes | prior: none | end: unused | no quote
other deployed: neural field, initialization, functional form, universal approximator
other open: epoch, multilayer perceptron, activation function, tensor, automatic differentiation, gradient descent, Adam optimizer, learning rate, conditioning, FiLM, validation set, warm start, training loss, in-sample score, concatenation
```

## My predictions (Week 6, made in the tutor session before seeing any Section 3–6 result)

1. **§3 arrow of time:** the sunspot process has time reversibility — the past will not predict the future
   noticeably better than the future predicts the past — which points to a shared cause (hot spots) rather
   than triggering.
2. **§4 two bases:** adding history helps more on the neural field than on the Week 4 champion.
3. **§5 ablation:** adding history beats no history by a real difference (larger than the resolution floor).
4. **§6 leaky `<=`:** the leak gives only a small gain ("a little overfitted model") — i.e. smaller than
   Week 5's worst leak of +4.57 nats per hemicycle-year.
