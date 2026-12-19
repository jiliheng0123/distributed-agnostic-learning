# Distributed agnostic learning

**Liheng Ji** · Research drafts · 19 December 2026

How much communication can distributed learners save when they may return any binary classifier that competes with the best member of a hypothesis class? These two manuscripts study different accuracy guarantees and communication models. Each includes its own proofs.

## The Star Number Characterizes Exact Distributed Agnostic Learning

[Read the manuscript (PDF)](./Star-Number-Exact-Learning.pdf) · Draft 21

The learner must match or beat the best empirical mistake count on a public finite domain, with no promise on that count. For a fixed binary class and a fixed number of sites, the draft shows that randomized learning with unrestricted binary output has polylogarithmic communication cost if and only if the star number is finite. It also studies what changes when the protocol must be deterministic, return a member of the class, or report the optimal mistake count.

The question is motivated by [Filmus, Mehalel and Moran, ICML 2022, Section 6](https://proceedings.mlr.press/v162/filmus22a/filmus22a.pdf).

## Communication Exponents for Distributed Agnostic Learning

[Read the manuscript (PDF)](./Communication-Exponents.pdf) · Draft 20

Two parties may send bits or labeled examples. The draft studies additive error $\varepsilon$ in the worst case over $n \leq \lceil\varepsilon^{-4}\rceil$ records. For halfplanes, it gives an exponent of $1$ for randomized learning with unrestricted binary output and $4/3$ for deterministic learning, randomized proper learning, and randomized estimation of the optimal error, up to logarithmic factors. It also treats higher-dimensional halfspaces and classes of fixed VC dimension.

The question is motivated by [Kane, Livni, Moran and Yehudayoff, COLT 2019, Sections 2.2 and 3.4](https://proceedings.mlr.press/v99/kane19a/kane19a.pdf).

## Status

These are preliminary manuscripts. They have not been peer reviewed. The mathematical claims and literature coverage still require independent verification. OpenAI ChatGPT contributed to the formulation of research questions, proof development, literature searches, writing, and internal checks. Corrections and pointers to relevant work are welcome.
