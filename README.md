# Artificial-Superintelligence-in-Finance-from-AGI-emergence-to-post-human-decision-making-Paradigms
ASI trading models reveal a Regularization Paradox: increasing model complexity worsens performance due to market noise. Using 484 days of S&amp;P 500 data, Transformers outperform ASI-scale MoE models. Weak-to-Strong supervision stabilizes overfit models, acting as essential regularization beyond a financial fragility threshold.

The deployment of Artificial Superintelligence (ASI) in financial markets reveals a
counterintuitive "Regularization Paradox": while architectural scaling increases model
capacity, unconstrained optimization on noisy market data induces catastrophic
overfitting, with Weak-to-Strong Generalization (W2SG) serving as a critical stabilizing
mechanism. Utilizing 484 days of real S&P 500 data, we evolve trading architectures
from linear benchmarks [1] through Transformers to dynamic Mixture-of-Experts
networks [2], testing supervision protocols [3] across generational boundaries. We
observe non-monotonic capability scaling: Transformer architectures (Gen 2) achieve
superior risk-adjusted returns (Sharpe 0.969), while complex ASI-proxies (Gen 3) collapse
to negative performance (Sharpe -1.034) when trained on ground-truth returns.
Critically, Gen 3 models constrained by Weak-to-Strong supervision (mimicking Gen 0
linear heuristics) achieve positive returns (Sharpe 0.402), yielding a negative
performance gap of -1.436. This indicates that weak supervision functions not as a
capability limitation but as algorithmic regularization, preventing overparameterized
architectures from memorizing market noise. We identify the Financial Fragility
Threshold: the complexity boundary where model capacity exceeds market signal-to-
noise ratio, necessitating supervisory constraints for basic operation rather than merely
alignment.
