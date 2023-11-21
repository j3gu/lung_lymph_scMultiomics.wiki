
# Statistical modeling with single cell data

## Modeling expression using relative TFs

### Dictys: the stochastic kinetic model

1. Model specifications

$x_i(\tau)$: log gene expr level for gene i at hypothetical time $\tau$.    
$\alpha_i$: basal transcript level for gene i (initial rate).  
$\beta_{ji}$: regulatory strength of gene j (e.g transcription factor) on gene i.  
$W_k(\tau)$: any time-dependent processes contributing to transcription rate that are independent from TFs (e.g treatment effect, cell cycle).   
$\sigma_{ik}$: the influence of $W_k(\tau)$ on each gene i. 

2. Model equations 
 
![image](https://github.com/j3gu/lung_immune_fine_mapping/assets/17937089/163247d4-2dba-49e3-b5b6-9ea66970de0b)

This equation has a steady-state solution for each cell at $\tau \rightarrow \infty$. Without regularization (no $-x_i(\tau)$ term, the steady-state rate for all cells on average would be $x^{ss} = -(\beta^T)^{-1}\alpha$. For each cell, the steady-state counts can be modeled as 

![image](https://github.com/j3gu/lung_immune_fine_mapping/assets/17937089/fe3e6b42-7214-4b41-b6bc-c7aa9875f2bb)

where $\omega$ does not depend on time but contributing to the correlation among genes.

**Notes:**

The relative gene abundance ($p_{ki}$) consists of the true gene expression vector $x_k^{(ss)}$ and known confounders (e.g from PCA). With that, we can model the final UMI read count for each gene i as $y_{ki} \sim \text{Binom}\(n_k, p_{ki}\)$.
 
# Downstream analyses 

## TF Footprinting

The predictions of TF binding sites are typically done through TF enrichment and motif finding. However, the predicted regions are usually not precise. To address this problem, we can utilize Tn5 insertion sequence to identify footprint bases where the amount of insertions are significantly more depleted than the flanking regions. This deletion implies that Tn5 is unaccessible to cut due to the binding of TFs. 

### Statistical testing 
1. Wellington algorithm
* performs binomial test on both strands and then combine p-values 
* select p-value threshold, infer parameters for footprint and shoulder lengths through MLE
* greedy search the footprint sites

2. DNase2TF 
* Binomial test for number of cuts in a candidate region smaller than expected by chance 
* Identify boundary by comparing z scores

### Plotting 
1. ArchR
* Aggregate genome-wide Tn5 insertions for each motif
* Make distribution plots for Tn5 insertions around motif center 
* Take account of Tn5 sequence bias





