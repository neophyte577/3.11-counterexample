# On the number and sizes of coalescence classes in finite Markov chains
Paul Luongo

This repository contains a paper addressing several questions raised in

G. R. Grimmett and M. Holmes, *Coalescence in Markov Chains*,  
*Journal of Theoretical Probability* **39** (2026), article 49.  
[doi:10.1007/s10959-026-01500-w](https://doi.org/10.1007/s10959-026-01500-w).  
Preprint: [arXiv:2510.13572](https://arxiv.org/abs/2510.13572).

The investigation grew out of a six-state counterexample to Open Problem 3.11. Although the number of eventual coalescence classes under a fixed i.i.d. random map grand coupling is almost surely constant, their sizes need not be. In the counterexample there are always two classes with cardinality profiles (2, 4) and (3, 3) occurring with equal probability. 

The six-state construction furnishes the organizing principle of the paper. The six states, introduced as vertices of two disjoint paths, subsequently reappear as edges of a bipartite multigraph. This reinterpretation leads to a characterization of the pairs of cardinality profiles which can occur under a single grand coupling of an irreducible chain. Two distinct profiles of $r$ classes on $n$ states are so attainable if and only if they have the same number of singleton classes, from which it follows that the least number of states admitting $r\geq2$ classes of varying sizes is $r+4$.

We also characterize the strictly positive transition matrices admitting two classes of varying sizes and extend the characterization on six states to arbitrary irreducible matrices. The classical equal stationary mass theorem yields an affirmative answer to Open Problem 3.8. More generally, for almost every transition matrix on a prescribed strongly connected support, the eventual classes under every grand coupling coincide almost surely with the cyclic classes.

Finally, two features of the original counterexample recur throughout the paper. The transition matrix has identical rows and the eventual classes are the fibers of the first map. We show that both features may be imposed without altering either the stationary distribution of an irreducible chain or the law of its eventual coalescence partition.