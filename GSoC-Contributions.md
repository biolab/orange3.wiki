These are the student contributions that the Orange project obtained
through [Google Summer of  Code][GSoC] program through the years.
If you're looking for next-year's ideas, they're [here][ideas].

[GSoC]: https://summerofcode.withgoogle.com
[ideas]: https://github.com/biolab/orange3/wiki/Google-Summer-of-Code

<!-- Template for adding new projects:

### Project Title

by [**Name / handle**](#optional link to yourself)

Short project description, followed by a list of relevant links with visible contributions. Make two empty lines between headings. Use preview. See examples.

* https://github.com/biolab/orange3/pulls?q=is:pr+author:<USERNAME>
* https://github.com/biolab/orange3/commits/master?author=<USERNAME>
* http://blog.biolab.si/2016/08/05/rule-induction-part-i-scripting/

-->


GSoC 2016
---------

### Orange Add-on: Recommendation

by **Salva Carrión**

Add-on for Orange3 to include support for recommender systems. For this purpose, we've built an efficient and unified interface to tackle the problem of collaborative filtering (CF). The scripting library is the core of the add-on, which includes a number of published factorization algorithms as well as methods to optimize them and analyze their outcomes.

* [Orange3-Recommendation (add-on)](https://github.com/biolab/orange3-recommendation)
* [Contributions to Orange3-Recommendation](https://github.com/biolab/orange3-recommendation/commits/master?author=salvacarrion)
* [Documentation for Orange3-Recommendation](http://orange3-recommendation.readthedocs.io)
* [Blog: Making recommendations](http://blog.biolab.si/2016/08/19/making-recommendations)


### Orange Add-on: Educational Series

by **Primož Godec**

An educational series of Orange widgets can be used for a demonstration of several key data mining and machine learning procedures in a classroom. The widgets are useful for beginners to understand the inner working of key algorithms in the data mining and for teachers to be able to visually explain various methods. The result of my work as a part of GSoC are three widgets that are part of the Orange Educational Add-on: Interactive *k*-Means widget, Polynomial Classification widget and Gradient Descent widget. 

* [Orange3-Educational add-on](https://github.com/biolab/orange3-educational)
* [Primož's pull-requests on Orange3-Educational](https://github.com/biolab/orange3-educational/pulls?q=is%3Apr+author%3APrimozGodec)
* [Primož's pull-requests on Orange](https://github.com/biolab/orange3/pulls?q=is%3Apr+author%3APrimozGodec)
* [Primož's contribution to Orange3-Educational Add-on](https://github.com/biolab/orange3-educational/commits/master?author=PrimozGodec)
* [Primož's contribution to Orange](https://github.com/biolab/orange3/commits/master?author=PrimozGodec)
* [Documentation for Orange3-Educational add-on](http://orange3-educational.rtfd.io/)
* [Blog: Polynomial Classification](http://blog.biolab.si/2016/08/16/polynomial-classification/)
* [Blog: Interactive k-Means](http://blog.biolab.si/2016/08/12/interactive-k-means/)


### Porting Table to pandas' DataFrame

by **Sašo Stanovnik**

This project consolidates the whole Orange data structure architecture and ports it to pandas, which provides a stable and mature framework for data storage. It includes an API redesign, a massive amount of refactorings and improvements and the removal of several legacy, unused behaviours. The aim is to make Orange more accessible to users already familiar with pandas, while still preserving as much compatibility with the existing Orange interaction as possible and where sensible. The result is a completely functional core Orange, save for undiscovered bugs. Extensive documentation of the changes, a migration guide, and a further work list exist in the Orange wiki.

* [Sašo's pull-requests on Orange](https://github.com/biolab/orange3/pulls?q=is%3Apr+author%3Asstanovnik)
* [Sašo's contribution to Orange](https://github.com/biolab/orange3/pull/1347)
* [Sašo's contribution to Orange3-Text add-on](https://github.com/biolab/orange3-text/pull/97)
* [Wiki: Pandas Migration](https://github.com/biolab/orange3/wiki/pandas-migration)
* [Specification and work log](https://docs.google.com/spreadsheets/d/1yAGeUYut71Imd1c0YGgqp-QgmwtCQZfm9fat_mHvGcQ/)


### Orange Add-on: Text Mining

by **Aliaksei Sukharevich**

The goal of this project was to improve the Orange3-Text add-on and make it an even more powerful tool for text mining. During the project Twitter's and Wikipedia's public RESTful services were connected to the add-on. Some of the already existing widgets and modules were redesigned and/or reimplemented (Preprocess Text, Topic Modeling, Bag of Words and Tf-Idf). Finally, Simhash, N-grams and POS Tagging widgets were introduced.

* [Orange3-Text add-on](https://github.com/biolab/orange3-text)
* [Alexey's pull-requests on Orange3-Text add-on](https://github.com/biolab/orange3-text/pulls?q=is%3Apr+author%3As-alexey)
* [Alexey's pull-requests on Orange](https://github.com/biolab/orange3/pulls?q=is%3Apr+author%3As-alexey)
* [Alexey's contribution to Orange3-Text add-on](https://github.com/biolab/orange3-text/commits/master?author=s-alexey)
* [Alexey's contribution to Orange](https://github.com/biolab/orange3/commits/master?author=s-alexey)
* [Documentation for Orange3-Text add-on](http://orange3-text.readthedocs.io/)
* [Blog: Rehaul of Text Mining Add-on](http://blog.biolab.si/2016/07/05/rehaul-of-text-mining-add-on/)


### Rule induction (CN2)

by **Matevž Kren**

The goal of the project was foremost to implement supervised rule induction algorithms and rule-based classification methods, but also to devise a more general framework of replaceable individual components that users could fine-tune to their needs. The core result of my work is a scripting library, which can be easily extended to implement additional separate-and-conquer algorithms. Also included are two widgets, which showcase  several CN2 induction algorithms by the way of visual programming.

* [Matevž’s pull request on Orange](https://github.com/biolab/orange3/pull/1397)
* [Matevž’s other contributions to Orange](https://github.com/biolab/orange3/commits/master?author=matevzkren)
* Documentation: [Reference](http://docs.orange.biolab.si/3/data-mining-library/reference/classification.html#cn2-rule-induction), [Tutorial](http://docs.orange.biolab.si/3/data-mining-library/tutorial/classification.html#rule-induction), [Widget 1](http://docs.orange.biolab.si/3/visual-programming/widgets/classify/cn2ruleinduction.html), [Widget 2](http://docs.orange.biolab.si/3/visual-programming/widgets/classify/cn2ruleviewer.html)
* [Blog: Rule Induction (Scripting)](http://blog.biolab.si/2016/08/05/rule-induction-part-i-scripting/)

Documentation will be available upon merge and is included in the PR.


GSoC 2012
---------

### Computer Vision Add-On for Orange

by **Andrej T.**

Development of a add-on (set of widgets for Orange Canvas) that will introduce computer vision functionality to Orange. The core of the add-on will be the Python computer vision library OpenCV. The development of this add-on and the gathered findings will be then used for improving the Orange core.


### Multi-Target Learning for Orange

by **Miran Levar**

Orange already has a multi-target tree learner, but it is written in python and is therefore slow, especially when used in a random forest. Implementing the multi-target tree learner in C++ would quicken classification considerably and also lower its spatial complexity. The tree learner would be based on the Top-down induction of clustering trees proposed by Blockeel and De Raedt and would extend Orange's SimpleTreeLearner. Because tree learning algorithms really come to life inside random forests, integration with Orange's random forest would be another focal point. Orange is progressing towards version 3.0, therefore the implemented code would be integrated with the new version. Once the algorithms are implemented and integrated, an experimental study would be performed comparing the implemented multi-target tree classifier with established multi-target classifiers (e.g. PLS, Bayesian classifiers) on benchmark datasets. Finally, tests, documentation and scripting reference would be written.


### Widgets for Statistics

by **Amela Rakanović**

The goal of this project is implementing a set of standard statistical methods in Orange in its own spirit and style. A lot of code for various statistical methods already exists in Python; we will not reimplement what we can reuse. The bulk of the work will be implementation of widgets and not of statistical computation. It is my hope that the project will encourage others to contribute more widgets of this kind.


GSoC 2011
---------

### 2D Visualization Using PyQt

by **Noughmad**

Replace the current graph framework based on PyQwt with a pure Qt implementation. This allows greater flexibility, which would be used to make graphs prettier and more readable. It also removes a dependency on PyQwt, which is not available for Python 3.


### Matrix Factorization Techniques for Data Mining

by [**Marinka Žitnik**](http://helikoid.si/)

Our objective is to provide the Orange community with a unified and efficient interface to matrix factorization algorithms and methods. For that purpose we will develop a scripting library which will include a number of published factorization algorithms and initialization methods and will facilitate the combination of these to produce new strategies. Extensive documentation, working examples and visualization methods will be provided to help with the interpretation of the results.

* https://github.com/marinkaz/nimfa
* http://nimfa.biolab.si


### Multi-Label Classification

by **Wencan Luo**

The main goal of multi-label classification is to extend the Orange to support multi-label, including dataset support, two basic multi-label classifications-problem-transformation methods & algorithm adaptation methods, evaluation measures, GUI support, documentation, testing, and so on.