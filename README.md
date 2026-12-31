# Distributed agnostic learning

**Liheng Ji** · Research drafts · Last updated 31 December 2026

How much communication can distributed learners save when they may return any binary classifier that competes with the best member of a hypothesis class? These two manuscripts study different accuracy guarantees and communication models. Each includes its own proofs.

## The Star Number Characterizes Exact Distributed Agnostic Learning

[Read the manuscript (PDF)](./Star-Number-Exact-Learning.pdf) · 31 December 2026 · 19 pages

The learner must make at most as many mistakes as the best classifier in a fixed binary class, no matter how large that minimum is. We allow randomized protocols to output any binary classifier. For a fixed number of sites, such a protocol can achieve this guarantee with polylogarithmic communication if and only if the class has finite star number. The proof builds on an exact protocol for thresholds on the real line.

For every infinite class, deterministic learning, randomized proper learning, and exact computation of the minimum mistake count each require $\Omega(N)$ bits in the worst case, where $N$ is the size of the public domain. These lower bounds hold even for two sites.

The question is motivated by [Filmus, Mehalel and Moran, ICML 2022, Section 6](https://proceedings.mlr.press/v162/filmus22a/filmus22a.pdf).

## Communication Exponents for Distributed Agnostic Learning

[Read the manuscript (PDF)](./Communication-Exponents.pdf) · Draft 20 · 19 December 2026

Two parties may send bits or labeled examples. The draft studies additive error $\varepsilon$ in the worst case over $n \leq \lceil\varepsilon^{-4}\rceil$ records. For halfplanes, it gives an exponent of $1$ for randomized learning with unrestricted binary output and $4/3$ for deterministic learning, randomized proper learning, and randomized estimation of the optimal error, up to logarithmic factors. It also treats higher-dimensional halfspaces and classes of fixed VC dimension.

The question is motivated by [Kane, Livni, Moran and Yehudayoff, COLT 2019, Sections 2.2 and 3.4](https://proceedings.mlr.press/v99/kane19a/kane19a.pdf).

## Status

These are preliminary manuscripts. They have not been peer reviewed. The mathematical claims and literature coverage still require independent verification. OpenAI ChatGPT contributed to the formulation of research questions, proof development, literature searches, writing, and internal checks. Corrections and pointers to relevant work are welcome.
