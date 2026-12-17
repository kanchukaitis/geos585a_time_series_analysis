# GEOS 585A Applied Time Series Analysis

## Overview
This is a graduate statistics coures with a programming component taught in the Department of Geosciences and the Laboratory of Tree-Ring Research at the University of Arizona.  The course was developed and taught for many years by David Meko at the Laboratory of Tree-Ring Research. This version, first taught in Spring 2027, adapts and updates his materials, including a move of the computing environment from MATLAB to Python.  The full syllabus is available [here](https://github.com/kanchukaitis/geos585a_time_series_analysis/blob/main/geos585a_syllabus.pdf).

This course is designed as a graduate-level class in a format that introduces the theory and practice of time series analysis in both the time and frequency domains.  Methods are introduced hierarchically, beginning with terminology and exploratory graphics, moving through descriptive statistics, and ending with modeling.  Topics include the categories and characteristics of time series, probability distributions, autocorrelation and persistence, the spectrum and spectral analysis, autoregressive-moving-average (ARMA) modeling, trend and nonstationarity, filtering, irregularly sampled time series, cross-correlation, coherence, and regression for prediction and hindcasting and its validation.  The course emphasizes practical, hands-on analysis and includes instruction and training in Python and in the management and manipulation of time series data.

Each student works throughout the semester with one or more time series of their own choosing — ideally drawn from their own research — applying each method in turn as it is introduced.  The major outcome for the class is a coherent set of analyses of a substantial time series dataset (or datasets).  Ideally, your analyses could provide material for a thesis chapter or contribute to a peer-reviewed article.

The class meets Tuesdays and Thursdays, 12:30 to 1:45 PM, in Room 424 of the Bryant Bannister Tree-Ring Building.

## General Schedule

January 14 - Course introduction and setting up Python

January 19 to January 21 - Properties of time series

January 26 to January 28 - Probability distributions

February 2 to February 4 - Autocorrelation

February 9 to February 11 - The spectrum

February 16 to February 18 - Autoregressive-moving-average (ARMA) modeling

February 23 to February 25 - _No class (PACLIM workshop)_

March 2 to March 4 - Trend and nonstationarity

March 9 to March 11 - _No class (Spring Break)_

March 16 to March 18 - Filtering

March 23 to March 25 - _No class (Earth Week)_

March 30 to April 1 - Irregular time series

April 6 to April 8 - Cross-correlation

April 13 to April 15 - Coherence

April 20 to April 22 - Regression, prediction, and hindcasting

April 27 to April 29 - Model validation

May 4 - Synthesis and last day of class

## Why Python?
My own programming career started in FORTRAN and moved to MATLAB, a language I've now spent more than 25 years using effectively and (mostly) without complaint, and in which this course was taught for many years.  But with an increasing number of jobs for graduate students **outside** academia and with the rise of Python as the _de facto_ language of data science, I've moved my data analysis classes to Python.  This has involved some growing pains (for me!), but in the end I hope that the chance to learn statistical techniques in a language so widely used across so many fields will be worth the extra trouble.  If you are coming from MATLAB yourself, the [NumPy for MATLAB users](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html) guide is a very useful translation table.  Particularly for earth and environmental scientists relatively new to Python, Martin Trauth's book [Python Recipes for Earth Sciences](https://link.springer.com/book/10.1007/978-3-031-07719-7) provides a useful and broad introduction solidly grounded in various types of analyses.

## Recommended Software Installation
Setting up takes four steps, and we'll also go through them **live** in class on January 14th if you get stuck.

1. **Install Python with [Miniforge](https://conda-forge.org/download/).**  Miniforge is a small, free installer that gives you Python and the `conda` package manager, set up to use the community-maintained [conda-forge](https://conda-forge.org/) package channel.  Once installed, it is called from the shell, terminal, or command line simply as `conda`.  A cheatsheet of `conda` commands can be found [here](https://docs.conda.io/projects/conda/en/latest/user-guide/cheatsheet.html).  If you already have Anaconda or Miniconda installed, that totally works too - no need to change if you've already got it working! 
2. **Install [Visual Studio Code](https://code.visualstudio.com/download)** for your system, then, within VS Code, install the **Python** and **Jupyter** extensions (both from Microsoft).
3. **Create the course environment** from the [environment.yml](https://github.com/kanchukaitis/geos585a_time_series_analysis/blob/main/environment.yml) file in this repository.  From a terminal (on Windows, the 'Miniforge Prompt'), in the folder where you've downloaded or cloned this repository:
   ```
   conda env create -f environment.yml
   conda activate geos585a
   ```
4. **Test your system.**  Open VS Code, create a new notebook, choose the `geos585a` environment as the kernel (top right of the notebook), and run:
   ```python
   import numpy, scipy, pandas, matplotlib, statsmodels, sklearn
   print("Ready for GEOS 585A!")
   ```

Notes:
* You do not need to install Jupyter or iPython separately: the course environment above includes them, and VS Code's Jupyter extension runs notebooks directly.
* **If you have an older operating system, the current version of Miniforge might not work on your system** - we can find a solution for you though
* macOS comes with a pre-installed version of Python, but it is used behind the scenes by the operating system.  Please don't use or modify it for this class! 
* For a more detailed, step-by-step walkthrough of conda and environments, see the [installation narrative](https://github.com/kanchukaitis/geog696f_space_time_methods/blob/main/geog696f_installation_narrative.md) we developed for a coding bootcamp, along with its accompanying 17 minute [YouTube video](https://www.youtube.com/watch?v=PDZDK6QQ1q4).  It uses Miniconda rather than Miniforge, but the steps are otherwise the same.

## Environment
The [environment.yml](https://github.com/kanchukaitis/geos585a_time_series_analysis/blob/main/environment.yml) file in this repository creates a [conda virtual environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) named `geos585a` with the libraries, packages, and dependencies used in Spring 2027's version of the course.  If a package is added during the semester, you can simply update your environment with:
```
conda env update -f environment.yml --prune
```

## Integrated Development Environments (IDE)
Unlike MATLAB and R (via RStudio), there is no single software package used for Python development.  Indeed, you could develop Python with just text files and the command line.  In this class I will use [VS Code](https://code.visualstudio.com/), a free and multi-language IDE.  You can also develop your code entirely in [Jupyter notebooks in your browser](https://docs.jupyter.org/en/latest/running.html) if you wish.  Another popular IDE is [PyCharm](https://www.jetbrains.com/pycharm/).  Finally, there is [Positron](https://positron.posit.co/), from the makers of RStudio, which is free and will feel familiar if you already use RStudio.

It isn't important which IDE you choose.

## Getting Started with Python
If you'd like some additional materials for getting started with Python, here are some possibilities:

- DataCamp has many good online courses, which you can often get for free, including [Introduction to Python](https://www.datacamp.com/courses/intro-to-python-for-data-science), [Intermediate Python](https://www.datacamp.com/courses/intermediate-python), and [a whole lot more](https://www.datacamp.com/category/python?showAll=true).
- There is a Software Carpentries [introductory Python tutorial](https://swcarpentry.github.io/python-novice-gapminder/)
- University of Helsinki offers a [free online MOOC on Introduction to Python](https://programming-23.mooc.fi/)
- Harvard's [CS50 Introduction to Programming with Python](https://cs50.harvard.edu/python/2022/) is available online for free

## Github
Although not strictly required for this course, I encourage you to use Git and Github to streamline your access to and use of the notebooks created for this class, as well as advance your own development of reproducible and readily shareable code.  Here are some good places to start:

* Software Carpentry's [Version Control with Git](https://swcarpentry.github.io/git-novice/)
* Jonathan King's [Github Tutorial](https://jonking93.github.io/Github-Tutorial-Workshop/workshop/welcome)

## Interested in more?
I also teach [GEOG 696F 'Python for Spatial and Temporal Data Science'](https://github.com/kanchukaitis/geog696f_space_time_methods) and GEOG 696C 'Spatiotemporal Data Analysis', which goes deeply into linear algebra for statistics, empirical orthogonal function (EOF) analysis, and singular spectrum analysis.  Both are taught in Python.

## Acknowledgments
This course is built on the materials David Meko developed and refined over many years of teaching GEOS 585A at the Laboratory of Tree-Ring Research.

## Contact
Did you find this course material useful?  Want to share ideas?  Find some bugs?  Feel free to contact me at [kanchukaitis@arizona.edu](mailto:kanchukaitis@arizona.edu)
