


# A primer for Canonical Correlational Analysis (CCA)
###### Author: Cedric Xia
### [1. Introduction to CCA](#intro)
### [2. Recent neuroimaging papers using CCA](#papers)
### [3. Sparse CCA](#sCCA):
##### [a. Regularization](#reg)       [b. Sparsity](#spa)         [c. Implementations](#sCCAmethods)

<a name="intro">
# Introduction to CCA 
**What is CCA?**
* CCA is a multivariate analysis tool that answers the main question:
> How are the best linear combinations of the variables in two datasets of the same subjects relate to each other?

 For example, say you have genotype profiles (50 measures) and blood lipid profiles (40 measures) on 40 mice. You want to know if there exists a (or more) pattern(s) of genotypes that are highly correlated with a particular pattern of lipid profile. *CCA is your friend*.

* For a brief introduction, click [here](http://researchsupport.unt.edu/class/mike/6810/Cancorr.pdf), especially if you are wondering how CCA relates to Principle Component Analysis(PCA) and multivariate regression(MR). 

<a name="papers">
**A list of important papers using CCA** (will update with more):

   1. [Smith et. al, 2015, *Nature*](http://www.nature.com/neuro/journal/v18/n11/abs/nn.4125.html)

       > the authors correlated behavioral measures with functional connectivity measures on 460 Human Connectome Project. The main finding is that traits of successful people are highly correlated with a certain pattern of brain network connectivity.

   2. [Avants et. al, 2014, *NeuroImage*](http://www.sciencedirect.com/science/article/pii/S1053811913009841)

       > the authors found generalizable, structural MRI-derived cortical networks that relate to five distinct categories of cognition.

***

#Advanced CCA
**Overview**

Many extensions of CCA aim to overcome the limitations of the conventional CCA, namely, difficulty to interpret high dimensional results (e.g. *Sparse CCA* and *non-negative CCA*), overfitting (e.g. *Regularized CCA*) and being limited to two datasets (e.g. *Multidomain CCA*).

Numerous statistical approaches have been proposed and implemented. We will discuss them separately below.

**Sparse CCA**

*The Problem*:
  >a caveat of [traditional CCA] is that the resulting solution vectors have global extent i.e. cover the entire brain with basis vectors that are non-zero and may have both positive and negative values. ([Avants et. al](http://www.sciencedirect.com/science/article/pii/S1053811913009841))

*The Solution*: 
 >Sparse multivariate methods have advantages of interpretability and improved generalizability. ([Avants et. al](http://www.sciencedirect.com/science/article/pii/S1053811913009841))

 >Sparse CCA methods, like classical CCA, compute eigenvectors(in actuality, pseudo-eigenvectors)  that maximizes the pearson correlation beween the input modalities.

*Some math*:

Before we discuss each implementation individually, we have to talk about how sparsity is generally achieved with regression (CCA is essentially a regression that deals with two or more multivariate datasets.)


1. **Regularization**
   * To avoid the problem of overfitting (i.e. high accuracy of predicting of training data, but high error rate for testing data), regularization methods are used. Regularization is essentially imposing a penalty term/constraint to the cost function, so that less number of coefficients are preferred. 

   * This constraint can be implemented in a few forms, different in which they calculate the `norm`, or the 'size', of the penalty vector. So let's briefly review the different `norm`, or mathematically ![](http://www.sciweavers.org/upload/Tex2Img_1467929069/render.png). For a very good review of linear algebra,click [here](http://pages.cs.wisc.edu/~amos/412/lecture-notes/lecture14.pdf).

       | Norm |  Mathematical Expression | English  | Properties |
       |:-------------:|:-----------------------------:|:-----------------:|:--------:|
       | L1 norm|![L1 norm](http://www.sciweavers.org/upload/Tex2Img_1467931273/render.png)|the sum of absolute values of each element in a vector|Small coefficient contribute more|
       | L2 norm|![L2 norm](http://www.sciweavers.org/upload/Tex2Img_1467929550/render.png)|the square root of the sum of squared|large coefficient contribute more|
       | Lq norm|![Lq norm](http://www.sciweavers.org/upload/Tex2Img_1467929747/render.png)|the qth root of the sum of each element to the qth|the generalized form of L1 and L2 norm|
       | L infinity|![L infinity](http://www.sciweavers.org/upload/Tex2Img_1467930101/render.png)|the maximum of the absolute value of the elements| 


2. **Sparsity**

   * After familiarized with different norms, we can now talk about sparsity. When different norms are used in the regularization methods in the cost function, different effect on the coefficients, or solutions, can be achieved. They are also given different names (click [here](http://www.stat.cmu.edu/~larry/=sml/sparsity.pdf) for a comprehensive review):
  
       | Regularization method |  Norm used | Properties  |
       |:-------------:|:-----------------------------:|:-----------------:|
       |LASSO| L1 norm | 1.Sparsity (sets many coefficient to be zero); 2.select only one covariate from any set of highly correlated covariates 3.will only select at most n variables if n < p | 
       |Ridge| L2 norm | 1. better prediction accuracy; 2.harder to interpret in high dimension  |
       |Elastic Net| Two terms: L1 and L2 norm | 1. Properties of both LASSO and Ridge 2. Highly correlated variables will have similar coefficient, which is often desirable (Grouping effect)|

       Additional regularization methods used are *Group Lasso*, which related variables are either all in or all out, and *Fused Lasso*, which time series is considered to produce smooth solutions.

3. **Implementation** 

      * Three different implementations of SCCA have been published so far: `SCCAN`, `PMA` and `nscancor`: 

|Implementation | Regularization Used | Parameter Tuning | Seek Extra Dimensions | References |
|:--------------:|:-------------------:|:----------------:|:----------------:|:-----------:|
|`SCCAN` Sparse CCA in Neuroimaging| Lasso | Train/Test Split | ? | [Avants(1)](http://www.sciencedirect.com/science/article/pii/S1053811913009841) [Avants(2)](http://stnava.github.io/sccanTutorial/) |
|`PMA` Penalized Multivariate Analysis| Lasso | Cross-validation | ? | [Witten et. al] (http://faculty.washington.edu/dwitten/Papers/pmd.pdf) |
|`nscancor` Non-negative Sparse CCA | Elastic Net or Lasso | Cross-validation | General Deflation Scheme |  [Siggs(1)](https://cran.r-project.org/web/packages/nscancor/nscancor.pdf), [Siggs(2)](http://sigg-iten.ch/learningbits/2014/01/20/canonical-correlation-analysis-under-constraints/)|



