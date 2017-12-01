### Useful resources for those who join BBL as a new analyst, student, or post-doc.  

In general, the main tools we use include scripting languages (mainly bash, python), data analysis packages (R, MATLAB, SAS, STATA, SPSS), and imaging software packages (FSL, ANTS, AFNI, SPM). In general, it is recommended to start with [bash](#bash), [R](#r), [FSL](#fsl) (for fMRI), [ANTs](#ants) (for registration), and [ANTsR](#antsr).   [Github](#github) is of course critical for code maintenance and documentation via wikis; analysis team communication occurs on [Slack](#slack).  I have heard good things about [software carpentry workshops](http://software-carpentry.org/workshops/), if one is being offered soon/nearby .  

 
Please add to this page as you use it! Please offer comments and suggest alternatives.  

#Slack <a name="slack"></a> <img src="http://www.greenmellenmedia.com/wp-content/uploads/slack-chat.png" width="48">
Analysis team communication occurs on [Slack](https://slack.com/), a messaging service which integrates well with github and google drive.  This is preferred over email so all communication is public and others can benefit from shared knowledge. Ask for TDS to invite you.


#GitHub <a name="github"></a><img src="https://cdn4.iconfinder.com/data/icons/iconsimple-logotypes/512/github-512.png" width="48">
There are lots of good ones out there.  Ask for an invite to the BBL's private repos.  

For tutorials, see this [page](https://www.atlassian.com/git/).

Also check out this list [here](https://help.github.com/articles/good-resources-for-learning-git-and-github/)


Also check out egenn's excellent presentation [here](https://github.com/PennBBL/utils/blob/master/GitHubIntro_GennatasED.pdf)

Also [here](http://swcarpentry.github.io/git-novice/)


#BASH <a name="bash"></a> <img src=http://www.unixstickers.com/image/cache/data/stickers/binbash/Bash-new.sh-600x600.png width="68">

Bash scripting remains central to nearly all image processing and data organization on the filesystem.

Here are some tutorials which are [well reviewed](http://wiki.bash-hackers.org/scripting/tutoriallist) on the web:

* [Art of the command line](https://github.com/jlevy/the-art-of-command-line)

* [BashGuide](http://mywiki.wooledge.org/BashGuide)

* [Steve-Parker](http://steve-parker.org/sh/intro.shtml)

* [SWcarpentry](http://swcarpentry.github.io/shell-novice/)

#R <a name="r"></a><img src=https://www.rstudio.com/wp-content/uploads/2014/06/RStudio-Ball.png width="48">

Increasingly we try to do all of our data analysis in R.

1. IDE's
  * [R studio](https://www.rstudio.com/): a great front-end for R; tends to be most useful on your local machine not on the cluster.

2. Tutorials
  + [SWIRL](http://swirlstats.com/): R tutorials within R studio; many students swear by it

  + [O'Riley CodeSchool](http://tryr.codeschool.com/): Haven't used it, but good reviews on the web

  + [SW Carpentry](http://swcarpentry.github.io/r-novice-inflammation/): widespread, per report can be useful

  + [QuickR](http://www.statmethods.net/): a good, if overly concise website

  + [Cookbook for R](http://www.cookbook-r.com):  particularly useful for plotting examples

3. R-related tools
  + [R markdown](http://rmarkdown.rstudio.com/): a great tool for making R output into a nice, reproducible product

  + Other useful R markdown tutorials:

     http://rmarkdown.rstudio.com/lesson-1.html

     R markdown cheatsheet: https://drive.google.com/open?id=10uYmezSDrFbMtMYrVxsmU0CT9AxXsFKK

  + [Shiny](http://shiny.rstudio.com/): a great tool for making interactive web applications of graphs

#Jupyter<a name="Jupyter"></a> <img src=https://raw.githubusercontent.com/jupyter/design/master/logo/png-2x/jupyter-sq-text-left.png width="48">

[Jupyter](http://jupyter.org/) is an interactive computing environment that conveniently keeps your input and output in the same block that you can rearrange in a notebook format. You can share the notebook with other people for reproducible research, in addition to exporting it as .pdf, .html, .md,. etc. Jupyter was first developed for Python, but now supports 40+ languages (including R) via kernels.

[Set up Jupyter and R](https://www.continuum.io/blog/developer/jupyter-and-conda-r)

[R kernel for Jupyter](https://irkernel.github.io/)

 
#FSL<a name="fsl"></a> <img src=https://www.ndcn.ox.ac.uk/images/fmrib-carousel-images/fsl-is-a-comprehensive-set-of-analysis-tools-for-fmri-mri-and-dti-images/@@images/image/slide width="68">

FSL has an excellent [wiki](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/)

Also good to search their [listserv](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=fsl%20listserv) with questions:


#ANTs <a name="ants"></a><img src=http://miykael.github.io/nipype-beginner-s-guide/_images/logoANTS.png width="48">
The [documentation](http://stnava.github.io/ANTs/) on ANTs is a bit more spotty, but improving.  


#ANTsR <a name="antsr"></a>
[This](http://stnava.github.io/ANTsR/) is a great package, that we use more and more.  It is likely that many pipelines will be absorbed under this umbrella in the future.




