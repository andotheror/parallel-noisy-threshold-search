# Parallel Noisy Search: The Price of Location and Confirmation

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/parallel-noisy-threshold-search.html) | [DOI](https://doi.org/10.5281/zenodo.25753715)

How much time does parallelism save when a noisy binary search must return a reliable answer?

A learner searches n ordered positions using up to b independent comparisons per round with two known, distinct full-support response distributions on a finite alphabet. At vanishing error, location takes a leading log n divided by the information capacity of a noisy change-point experiment. Confirmation instead scales with log(1/δ)/b for target error δ, with a coefficient determined by both directional divergences. Parallel queries therefore give a logarithmic speedup for locating the threshold and a linear speedup for confirming it. The analysis also bounds the probability of error with a fixed number of adaptive rounds.

Keywords: noisy binary search, active learning, adaptive comparisons, parallel queries, noisy thresholds, channel capacity
