We are going to do two experiments.

1. **Experiment 1 compares Wilks vs. Monte Carlo**

If I can only afford 59 or 93 runs of my physics code, how trustworthy and noisy is the 95/95 upper limit compared to running it 100,000 times?

In nuclear safety analysis, there is a safety code that predicts a critical safety metric, like Peak Cladding or wall temperature rise. Because the inputs (power, flow rate, heat-transfer correlation multipliers) are uncertain, the output itself is not a single number, but a random variable. 

Regulators require 95/95 upper tolerance limit. That means two separate 95% numbers.
- 95% probability: We want to find the true 95th percentile of the output, e.g. the temperature below which falls 95% of the scenarios. 
- 95% confidence: Often safety codes take minutes to run, so we cannot run 100,000 Monte Carlo simulations to find that 95th percentile exactly. We can only run a few $n$ runs. We need a rule that guarantees, with 95% statistical confidence, that the estimated upper bound is at least as high as the true $y_{95}$

Suppose the code is executed $n$ times and simply the maximum value is taken as the safety limit. When does it fail? It fails if every single random run produce an output that falls below the true 95th percentile $y_{95}$. These runs are independent. The probability that at least one run falls above the 95th percentile with 95% confidence is given by the fact, that all probabilities must sum up to 1.

$$ 1 - 0.95^n \geq 0.95 \Longrightarrow n = 59 $$

The above formula:
- Does not care what the output distribution looks like
- Does not care how many uncertainty inputs we have (1 or 500)

However, relying only on one value to fall above the true $y_{95}$ is statistically noisy. If an unlucky run hits a 1-in-5000 extreme combination, we get a very extreme results, and the reported safety limit shoots way up, wasting the plant margin. To calm the noise down, a 2nd order Wilks' formula is used: run the code 93 times and take the 2nd largest value instead of the maximum. The math is the same binomial logic, failing only if 1 or 0 runs land above $y_{95}$:

$$ 1 - 0.95^n - n(0.05)(0.95^{n-1}) \geq 0.95 \Longrightarrow n = 59 $$

2. **Experiment 2 compares a GP vs. True Physics**

In TH, correlations like WRB-2 or Dittus-Boelter are built from experimental test loops and only cover a finite operating window (specific pressure, mass flux, and quality ranges). When engineers explore Gaussian Processes as modern replacements, either as fast surrogates for a slow code or as data-driven CHF predictors, GPs seem adequate for 2 reasons:
- They fit nonlinear curves smoothly with very few data points.
- Unlike standard neural network, a GP automatically outputs a mean predictor plus an uncertainty band, which looks tailor-made for nuclear safety limits.

The catch is that a standard GP has no physics inside it. Under the hood, the three textbook assumptions create major hazards:
- **Distance-based correlation (Stationary RBF Kernel)**: A standard Radial Basis Function kernel assumes two points have similar outputs only if their inputs are close together. As we move away from the training data, the correlation drops exponentially towards zero.
- **Mean reversion**: One we move away a few length scales outside training window, the GP forgets the trend it saw and smoothly pulls its prediction back to its prior mean. Using standard preprocessing, the prior is just the average of the data. Meanwhile, the uncertainty returns to prior variance. 
- **Noise vs. Ignorance**: Real test data has scatter (aleatoric uncertainty). It has to be included in the model.