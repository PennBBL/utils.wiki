author: Cedric Xia
#Introduction to Canonical Correlational Analysis (CCA)
**What is CCA?**
* CCA is a multivariate analysis tool that answers the main question:
> How are the best linear combinations of the variables in two datasets of the same subjects relate to each other?

 For example, say you have genotype profiles (50 measures) and blood lipid profiles (40 measures) on 40 mice. You want to know if there exists a (or more) pattern(s) of genotypes that are highly correlated with a particular pattern of lipid profile. *CCA is your friend*.

* For a brief introduction, click [here](http://researchsupport.unt.edu/class/mike/6810/Cancorr.pdf), especially if you are wondering how CCA relates to Principle Component Analysis(PCA) and multivariate regression(MR). 

**A list of important papers using CCA** (will update with more):

1. [Smith et. al, 2015, *Nature*](http://www.nature.com/neuro/journal/v18/n11/abs/nn.4125.html)

 > the authors correlated behavioral measures with functional connectivity measures on 460 Human Connectome Project. The main finding is that traits of successful people are highly correlated with a certain pattern of brain network connectivity.

2. [Avants et. al, 2014, *NeuroImage*](http://www.sciencedirect.com/science/article/pii/S1053811913009841)

 > the authors found generalizable, structural MRI-derived cortical networks that relate to five distinct categories of cognition.

#Advanced CCA
**Overview**

Many extensions of CCA aim to overcome the limitations of the conventional CCA, namely, difficulty to interpret high dimensional results (e.g. *Sparse CCA* and *non-negative CCA*), overfitting (e.g. *Regularized CCA*) and being limited to two datasets (e.g. *Multidomain CCA*).

Numerous statistical approaches have been proposed and implemented. We will discuss them separately below.
***
**Sparse CCA**

*The Problem*:
  >a caveat of [traditional CCA] is that the resulting solution vectors have global extent i.e. cover the entire brain with basis vectors that are non-zero and may have both positive and negative values. ([Avants et. al](http://www.sciencedirect.com/science/article/pii/S1053811913009841))

*The Solution*: 
 >Sparse multivariate methods have advantages of interpretability and improved generalizability. ([Avants et. al](http://www.sciencedirect.com/science/article/pii/S1053811913009841))

 >Sparse CCA methods, like classical CCA, compute eigenvectors(in actuality, pseudo-eigenvectors)  that maximizes the pearson correlation beween the input modalities.

*Implementations*:
Three different implementations of SCCA have been published so far: `SCCAN`, `PMA` and `nscancor`.

1. **SCCAN**: [Sparse CCA in Neuroimaging](http://www.sciencedirect.com/science/article/pii/S1053811913009841)
  * **main goal**: maximizes the Pearson correlation, in a rotated space, between non- negatively weighted columns of the two input matrices
  * **sparseness**: enforced by *l1* norm; only applied to the GM measures, not the psychometric measures;
  * **optimization**: used non-linear gradient descent, followed by a projection step
  * **projection step**: standard soft-thresholding opera- tion used in ‘1 optimizationwhich is easilymodified to include positivity constraints
  * **significance testing**: the authors did NOT use permutation testing. Instead, they used a training and testing paradigm (apparently as recommended by reviewers), which allows parameter selection for sparseness (s).
 * **parameter selection**: s=0.005,0.01,...,0.5. Then fit a polynomial model to map s-> SCCAN-correlation. The s that gives the highest correlation is chosen.
 * **testing data validation**: Corr(X_test * x_train, Y_test * y_train)
 * **univariate outcome**: To compare to a univariate analysis.PBAC-sub-scale≈vi where vi is a vector containing the subject GM values at a given voxel (so i takes values 1…p).Entry at ui is zero if pi is N0.01 (unadjusted) and 1 otherwise. Outcomeunivariate=Corr(Xtest*u, PBAC-sub-scaletest).

2. **PMA**: [Penalized Multivariate Analysis](http://faculty.washington.edu/dwitten/Papers/pmd.pdf), by Daniela M. Witten at University of Washington
  * *regularization*: lasso

3. **nscancor**:[Non-negative Sparse CCA](https://cran.r-project.org/web/packages/nscancor/nscancor.pdf)
  * *glmnet* this package uses glmnet to fit a GLM with lasso or elasticnet regularization
  * **sparseness**: The elasticnet mixing parameter, with 0≤α≤ 1. The penalty is defined as (1-α)/2||β||_2^2+α||β||_1. alpha=1 is the lasso penalty, and alpha=0 the ridge penalty.
  * **max correlation**: Because constrained canonical vectors no longer correspond to true eigenvectors of the cross- covariance matrix and are usually not pairwise conjugate (i.e. the canonical variables are not un- correlated), special attention needs to be paid when computing more than a single pair of canonical vectors. nscancor implements a generalized deflation (GD) scheme. For each domain, a basis of the space spanned by the previous canonical variables is computed. Then, the correlation of the current pair of canonical variables is maximized after projecting each current canonical vector to the ortho-complement space of its respective basis.

  **Regularization**
   * useful resources: 

     [1)](http://www.stat.cmu.edu/~larry/=sml/sparsity.pdf)
     
     [2)](https://en.wikipedia.org/wiki/Elastic_net_regularization)

     [3)](http://statweb.stanford.edu/~tibs/sta305files/Rudyregularization.pdf)
 






