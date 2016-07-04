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
 * **testing data validation**: <img src="http://www.sciweavers.org/tex2img.php?eq=%20Corr%28X_%7Btest%7Dx_%7Btrain%7D%2C%20Y_%7Btest%7Dy_%7Btrain%7D%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt=" Corr(X_{test}x_{train}, Y_{test}y_{train})" width="225" height="19" />, where <img src="http://www.sciweavers.org/tex2img.php?eq=X_%7Btest%7D%2C%20Y_%7Btest%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="X_{test}, Y_{test}" width="87" height="18" /> are testing data, and <img src="http://www.sciweavers.org/tex2img.php?eq=x_%7Btrain%7D%2C%20y_%7Btrain%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="x_{train}, y_{train}" width="99" height="17" /> are loadings obtained from passing training data to SCCAN as above
 * **




2. **PMA**: [Penalized Multivariate Analysis](http://faculty.washington.edu/dwitten/Papers/pmd.pdf), by Daniela M. Witten at University of Washington
  * 

3. **nscancor**:[Non-negative Sparse CCA](https://cran.r-project.org/web/packages/nscancor/nscancor.pdf)
  * 
 






