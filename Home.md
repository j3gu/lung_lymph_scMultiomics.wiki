## Understanding the stochastic kinetic model in Dictys

### Model specifications
$x_i(\tau)$: log gene expr level for gene i at hypothetical time $\tau$.    
$\alpha_i$: basal transcript level for gene i (initial rate).  
$\beta_{ji}$: regulatory strength of gene j (e.g transcription factor) on gene i.  
$W_k(\tau)$: any time-dependent processes contributing to transcription rate that are independent from TFs (e.g treatment effect, cell cycle).   
$\sigma_{ik}$: the influence of $W_k(\tau)$ on each gene i. 

The transcriptomic kinetics is modeled as follows:
 
![image](https://github.com/j3gu/lung_immune_fine_mapping/assets/17937089/163247d4-2dba-49e3-b5b6-9ea66970de0b)

This equation has a steady-state solution for each cell at $\tau \rightarrow \infty$. Without regularization (no $-x_i(\tau)$ term, the steady-state rate for all cells on average would be $x^{ss} = -(\beta^T)^{-1}\alpha$. For each cell, the steady-state counts can be modeled as 

![image](https://github.com/j3gu/lung_immune_fine_mapping/assets/17937089/fe3e6b42-7214-4b41-b6bc-c7aa9875f2bb)

where $\omega$ does not depend on time but contributing to the correlation among genes.

### Modeling relative gene abundance with scRNA-seq data

The relative gene abundance ($p_{ki}$) consists of the true gene expression vector $x_k^{(ss)}$ and known confounders (e.g from PCA). With that, we can model the final UMI read count for each gene i as $y_{ki} \sim \text{Binom}\(n_k, p_{ki}\)$.
 



