# Statistics HW

Interactive assignments for a statistics course, built around security and
cryptography topics.

## Final thesis

**[Detecting DDoS Attacks with Statistics](Thesis.html)** — *From Poisson
traffic models to sequential change detection* ([PDF](Tesina_DDoS_Statistics.pdf))

A DDoS attack is, statistically, a sudden change in the distribution of
network traffic, so detecting one is a sequential change-detection problem:
the trade-off is between false alarms (the average run length ARL₀) and
detection delay. The thesis builds a layered detector that reuses the tools
from the assignments below: traffic counts modelled as a Poisson process
(HMWK_9), with the central limit theorem for aggregation (HMWK_3); the
baseline estimated online with Welford's recurrences (HMWK_4); a first
threshold detector, shown to be unusable on its own because a per-second
α = 0.001 accumulates to ~86 false alarms a day; a CUSUM chart derived
from the Poisson log-likelihood ratio, which accumulates evidence over time
instead of judging each second in isolation; a chi-square test on packet
types (SYN, UDP, ICMP, other) to catch attacks that change the composition
of traffic more than its volume (HMWK_6); and a Bayesian base-rate
correction showing why, when attacks are rare, most alarms are false even
for an accurate detector (HMWK_7). In simulation (600 s, baseline
μ₀ = 100 pkt/s, attack at t = 300 s with μ₁ = 130 pkt/s) the CUSUM detects
the attack in about 3 s with ARL₀ ≈ 469 s. The limits of the Poisson model
for real, bursty traffic are discussed, with validation on real datasets
left as future work.

## Assignments

| File | Topic |
|------|-------|
| `HMWK_1` | **Private key to public key on a toy elliptic curve.** Scalar multiplication on y² = x³ + 7 (mod 17), point addition, double-and-add, and statistics of the resulting points (distribution, bits, correlation, avalanche effect). Compares a one-way function with a hash. |
| `HMWK_2` | **From wallet seed to Ethereum address.** The full BIP-39, BIP-32, BIP-44, secp256k1, Keccak-256 and EIP-55 chain computed in the browser, with the differences between generation, derivation, hashing, checksum and encoding. Includes Keccak vs SHA-3. |
| `HMWK_2A` | **Encryption and cryptanalysis: toy ECC vs Caesar.** The same message encrypted with both schemes, then attacked: letter-frequency analysis on Caesar (χ², bigrams, dictionary) and exhaustive search and baby-step giant-step on the restricted private key. |
| `HMWK_3` | **Aggregate scores: law of large numbers and central limit theorem.** m attackers against n systems under Bernoulli and Rademacher models. Sₙ, Sₙ/n and Sₙ/√n studied through trajectories, histograms, variances, and convergence in probability and in distribution. |
| `HMWK_4` | **Welford recurrences and sample statistics.** Derivation of the recursive formulas for mean, sum of squares and variance, with a numerical stability test; sample means and variances of m hackers on n systems compared with μ and σ² as n grows. |
| `HMWK_5` | **Riemann and Lebesgue integration, and the normal CDF.** Numerical integrals of nine functions with both approaches, including the Dirichlet and Thomae functions; Φ(x) computed with six methods (trapezoid, Simpson, series, erf approximations). |
| `HMWK_6` | **Statistical independence and the Chi-square test.** Contingency table built programmatically from a bivariate dataset, with marginal and conditional frequencies, expected frequencies under independence, the χ² statistic and its p-value. Interprets the result and separates statistical association from causality. |
| `HMWK_7` | **Modes of convergence, and Bayesian inference.** *Ex. 1:* the four modes (in probability, almost sure, mean square, in distribution), their implications, and which one each theorem uses — weak and strong LLN, the L² version, the CLT, plus consistency, asymptotic normality of the MLE and Glivenko–Cantelli. Simulations measure all three on coin flips, with a counterexample for every missing arrow (typewriter sequence, Xₙ = n on {U ≤ 1/n}, (−1)ⁿZ), and √n is explained through the additivity of variance, with correlated sums whose log–log slope moves from ½ to 1 as ρ grows. *Ex. 2:* conditional probability and Bayes' theorem, prior, likelihood, posterior and evidence, a diagnostic test with a discrete prior and a Beta–Binomial coin updated flip by flip under four priors, with credible versus confidence intervals and the limits of each choice. |
| `HMWK_8` | **Correlation and regression.** Covariance and the correlation coefficient r: samples with a chosen correlation, invariance under changes of units, and the effect of a single outlier. Least-squares derivation of a and b, r² as the share of variance explained, both regression lines with the check that r is the signed geometric mean of their slopes, and the proof that independence implies uncorrelation (with a counterexample for the converse). |
| `HMWK_9` | **Poisson process, parabolic regression and Cauchy–Schwarz.** *Ex. 1:* a simulated Poisson process, with interarrival times, arrival times and window counts compared with the exponential, Gamma and Poisson laws, and the theoretical results proved. *Ex. 2:* least-squares fit of y = ax² + bx + c, the coefficient of determination R², how it differs from the linear case and when it equals r². *Ex. 3:* two proofs of the Cauchy–Schwarz inequality, why it keeps r in [−1, 1], its geometric picture, and Hölder's inequality with a numerical check. |
| `HMWK_10` | **Stochastic processes, the Poisson limit and tail inequalities.** *Ex. 1:* the previous simulation extended to geometric Brownian motion and the Ornstein–Uhlenbeck process (exact one-step updates), with trajectories, theoretical means and 95% bands, and the distributions at time T compared with the log-normal, normal and Poisson laws. *Ex. 2:* proof that the multinomial with fixed expected counts λᵢ tends to independent Poisson(λᵢ) laws, with a simulation and the exact total variation distance against Le Cam's bound λ²/n. *Ex. 3:* proofs of Markov's and Chebyshev's inequalities for discrete and continuous distributions, the extremal laws that make them tight, and a comparison with the true tail probabilities of five distributions. |
