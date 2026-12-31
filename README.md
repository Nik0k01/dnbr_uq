We are going to do two experiments.

1. **Experiment 1 compares Wilks vs. Monte Carlo **
If I can only afford 59 or 93 runs of my physics code, how trustworthy and noisy is the 95/95 upper limit compared to running it 100,000 times?

In nuclear safety analysis, there is a safety code that predicts a critical safety metric, like Peak Cladding or wall temperature rise. Because the inputs (power, flow rate, heat-transfer correlation multipliers) are uncertain, the output itself is not a single number, but a random variable. 

Regulators require 95/95 upper tolerance limit. That means two separate 95% numbers.
- 95% probability: We want to find the true 95th percentile of the output, e.g. the temperature below which falls 95% of the scenarios. 
- 95% confidence: Often safety codes take minutes to run, so we cannot run 100,000 Monte Carlo simulations to find that 95th percentile exactly. We can only run a few $n$ runs. We need a rule that guarantees, with 95% statistical confidence, that the estimated upper bound is at least as high as the true $y_{95}$

