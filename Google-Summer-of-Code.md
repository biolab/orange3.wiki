Google Summer of Code
=====================

#### Jump straight to [ideas][ideas] below.

* [General information](#gsoc-2016--information)
  * [About Orange](#about-orange)
  * [Ideal student candidate](#ideal-student-candidate)
  * [How to start](#how-to-start)
  * [GSoC application resources](#gsoc-application-resources)
  * [Contact](#contact)
* [Project ideas](#project-ideas)
  * [Widgets in separate threads][task-widget-threads]
  * [Modernize/clean/unify widget GUI construction API][task-gui]
  * [Orange Add-on: Internet of Things][task-addon-iot]
  * [Orange Add-on: Statistics][task-addon-stat]
  * [**Porting Orange 2 widgets to Orange 3**][task-orange2]
  * [Orange package for Debian/Ubuntu GNU/Linux][task-debian]
  * [Telemetry and automatic bug submission][task-telemetry]
  * [Export OWS to Python code][task-export]

<!-- Markdown sans extensions sucks. :/ -->


![Orange - Data mining fruitful & fun!](http://i.imgur.com/GTUSUTJ.png)


#### About Orange

**Orange** is an open-source, cross-platform, component-based **data mining
and machine learning software suite** which features friendly yet powerful and
flexible **visual programming** front-end for exploratory **data analysis,
visualization, model construction, evaluation, and forecast**. It includes a
comprehensive set of components (we call them widgets) for data preprocessing,
feature scoring and filtering, modeling, model evaluation and exploration.
It is maintained and developed at the [Bioinformatics Laboratory][biolab] of
the [Faculty of Computer and Information Science][fri],
[University of Ljubljana][uni], [Slovenia][si]. 

**Website**: http://orange.biolab.si/  
**Wikipedia**: https://en.wikipedia.org/wiki/Orange_(software)

[biolab]: http://www.biolab.si
[fri]: http://www.fri.uni-lj.si/en/
[uni]: https://www.uni-lj.si/eng/
[si]: http://en.wikipedia.org/wiki/Slovenia
[website]: http://orange.biolab.si/
[wiki]: https://en.wikipedia.org/wiki/Orange_(software)

![Orange workflow screenshot](http://i.imgur.com/Nm0HUk9.png)



#### Ideal student candidate

Since Orange is mostly written in **Python 3**, the ideal student will have
strong skills in idiomatic Python :snake: and NumPy with at least two years of
experience. They would not be uncomfortable reading technical and scientific
articles. :mortar_board: They would also possess some knowledge of Git and GitHub
because this is how we roll. :octocat:  Some understanding of how GUI widget
toolkits behave and work (such as Qt in particular) is a strong plus.

The best candidates will understand the foundations of the [Unix Philosophy][READ-THIS]
and will chant its [koans][unix] regularly before bedtime. The best candidates
use a POSIX system because everyone knows [you can't develop on Windos][windos].

Google Summer of Code selection process is quite competitive. Accepted students
typically have thoroughly researched the technologies of their proposed project
and have been in frequent contact with potential mentors.

[READ-THIS]: https://en.wikipedia.org/wiki/Unix_philosophy
[unix]: http://catb.org/esr/writings/unix-koans/
[windos]: http://programmers.stackexchange.com/questions/51670/why-do-programmers-use-or-recommend-mac-os-x



#### How to start

Here's the recipe to win:

* Follow the [DOs and DON'Ts for students][dos-donts].
* Read the relevant sections in the [Student Manual][manual].
* Import the GSoC [timeline][timeline] (_iCal_) into your Google Calendar (or your other
  preferred calendar software).

If you're set to win with Orange:

* [Brush-up](https://try.github.io/) on your [Git skills](https://help.github.com/articles/good-resources-for-learning-git-and-github/).
* Download and [try Orange][website]. (If you're on GNU/Linux, please find partly
  outdated installation instructions somewhere in the Wiki.) Click around. Get a
  feel for what Orange can (and can't) do. Install add-ons (_Options → Add-ons_).
  Follow the tutorials on our [blog] and in [documentation].
* Join the [mailing list]. Talk about what you want to do. If we see you're
  willing to get involved, we are sure to review your proposal more favorably.
* Review the projects that were [contributed through GSoC] in the previous years.
* **Fill the [application forms][forms]**.

If you intend to come visit us in person, we share lunch (pizzas or Indian
food) on Fridays!

[blog]: http://blog.biolab.si/
[documentation]: http://orange.biolab.si/docs/
[dos-donts]: http://google-opensource.blogspot.si/2011/03/dos-and-donts-of-google-summer-of-code.html
[manual]: https://developers.google.com/open-source/gsoc/resources/manual
[contributed through GSoC]: https://github.com/biolab/orange3/wiki/GSoC-Contributions


#### GSoC application resources
[forms]: #gsoc-application-resources

* [Student Application Form](https://goo.gl/YckCPw) (ours) – you need
  to fill this, and you may edit it multiple times before deadline (25 March).
* [Student Application Form](https://summerofcode.withgoogle.com/get-started/)
  (Google's) – You need to sign up here as well to be in the system. Also submit
  a copy of your proposal here.
* [GSoC 2016 Timeline][timeline] – Don't miss the important dates. You should
  import the _iCal_ file into your calendar.
* [GSoC Student Manual][manual]
* [GSoC General Resources](https://developers.google.com/open-source/gsoc/resources/)

[timeline]: https://developers.google.com/open-source/gsoc/timeline



#### Contact
Open-source development includes open and transparent communication.
To step in contact with us, please use one of the preferred means of communication:

* the **[mailing list]** to discuss your GSoC application, proposed ideas,
  idea implementation details, ...,
* [Orange issue tracker][issues] for queries that look like issues (bugs,
  legitimate feature requests),
* [pull-requests section][pulls] for issues that include patches :+1: that
  fix them,
* (please join) [**#orange-dev** IRC channel on Freenode][irc] for low-latency
  discussions and almost instant feedback (provided we're around),
* email _info at biolab.si_ for private queries,
* contact the mentors directly (only if all else fails).

[issues]: https://github.com/biolab/orange3/issues
[pulls]: https://github.com/biolab/orange3/pulls
[irc]: https://webchat.freenode.net/?channels=#orange-dev



Project ideas
-------------
[ideas]: #project-ideas

Listed in no particular order, sometimes vague and incomplete, are some ideas
for projects that might be interesting to carry out during this year's
Google Summer of Code program.

If you'd like to discuss a particular implementation of any of these ideas,
or if you have questions regarding your _own_ idea, please join our
[mailing list] and don't be shy posing any questions there. :smiley:

To be clear, **your _own_ ideas that complement Orange are _most welcome_**!


[mailing list]: https://groups.google.com/forum/#!forum/orange-gsoc


[@kernc]: /kernc
[@nikicc]: /nikicc
[@janezd]: /janezd
[@VesnaT]: /VesnaT
[@astaric]: /astaric
[@lanzagar]: /lanzagar
[@thocevar]: /thocevar
[@mstrazar]: /mstrazar
[@BlazZupan]: /BlazZupan
[@ajdapretnar]: /ajdapretnar
[@markotoplak]: /markotoplak
[@ales-erjavec]: /ales-erjavec
[@acopar]: /acopar



#### Widgets in separate threads
[task-widget-threads]: #widgets-in-separate-threads

> Widgets in Orange currently run in a single thread. As widgets are 
conceptually mostly independent, given their inputs, they could frequently 
appear more responsive by working in parallel (in a real data-flow manner). 
The objective of this task is to modify Orange so that each widget could run 
in its own thread or process. The problem is exacerbated by the requirement of 
Qt GUI widgets (and everything that touches them) to run in the main 
application thread. The task requires one to navigate around this limitation 
with as little change as possible to existing widgets' codebase.

**Intensity:** hard  
**Extent:** limited  
**Severity:** wishlist  
**Involves:** Qt, threading  
**Mentors:** [@kernc], [@ales-erjavec]



#### Modernize/clean/unify widget GUI construction API
[task-gui]: #modernizecleanunify-widget-gui-construction-api

> Most Orange widgets rely on [_Orange/widgets/gui.py_][gui] module, which,
to be honest, shows age and the multitude of developers that worked on it.
The result is that widgets' windows don't always look uniform, some widgets'
windows' widgets don't behave as convenience would dictate, some important
and helpful widgets are unavailable, the API of _gui.py_ functions is not
uniform, ...

> The task assumes a much nicer _gui2.py_ that still plays reasonably
well with existing widgets' code and also accounts for [Widgets in
separate threads][task-widget-threads] task.

[gui]: https://github.com/biolab/orange3/blob/master/Orange/widgets/gui.py

**Intensity:** moderate  
**Extent:** extensive  
**Severity:** important  
**Involves:** Orange widgets, Qt, software architecture design  
**Mentors:** [@kernc]



#### Orange Add-on: Internet of Things
[task-addon-iot]: #orange-add-on-internet-of-things

> The recent availability of single-board computers allows for collection 
of large amounts of sensoric and streaming data. With a proper tool for 
analysis of such data, there is a huge potential of extracting relevant 
information for further use. 

> This task includes porting Orange to Raspberry Pi and development of widgets 
for reading data from Raspberry Pi sensors. Furthermore, this task also includes 
collecting streaming data through network to support reading data from other 
devices on the network or an online source such as a weather station.

**Intensity:** hard  
**Extent:** extensive  
**Severity:** wishlist  
**Involves:** Python, RPi  
**Mentors:** [@acopar]



#### Orange Add-on: Statistics
[task-addon-stat]: #orange-add-on-statistics

> In a desire to make Orange a complete data analysis software, we wish to
introduce simple statistics widgets to Orange. The new add-on would include
t-test (sample t-test, independent t-test, pair samples t-test + Bayesian counterparts, 
ANOVA (+ Bayesian ANOVA), Pearson's r, correlations, normalization, etc. We also wish 
to extend Box Plot widget to output basic statistics (mean, median, variance, confidence 
intervals, standard deviation) to a Data Table.

**Intensity:** moderate  
**Extent:** extensive  
**Severity:** wishlist  
**Involves:** Python, Qt  
**Mentors:** [@janezd], [@ajdapretnar], [@kernc]  



#### Porting Orange 2 widgets to Orange 3
[task-orange2]: #porting-orange-2-widgets-to-orange-3

> Orange has had a [long history][wiki]. There was a period when most of
Orange core was a custom C++ code, with glue code and widgets in Python 2
and PyQwt. It eventually proved hard to manage, so we migrated to the current
basic stack: Python 3, PyQtGraph, NumPy.

> We haven't yet managed to port all the widgets (there's so much to do!),
and we would really like to see the following widgets from Orange 2: [Nomogram], [Interaction Graph],
SOM ([self-organizing maps]) with viewer, Reliability (classifier reliability estimation), Ensemble,
and multiple visualization widgets.

> Any of those widgets can be a proposal itself!

**Intensity:** hard  
**Extent:** extensive  
**Severity:** important  
**Involves:** Orange 2, Cython  
**Mentors:** [@janezd], [@BlazZupan]

[Nomogram]: http://chem-eng.utoronto.ca/~datamining/dmc/docs/Nomograms.pdf
[Interaction Graph]: https://www.google.com/search?q=attribute+interactions
[self-organizing maps]: https://www.google.com/search?q=self-organizing+maps

#### Orange package for Debian/Ubuntu GNU/Linux
[task-debian]: #orange-package-for-debianubuntu-gnulinux

> GNU/Linux is one of our three target platforms. While the inferior platforms
enjoy prebuilt executable packages, GNU/Linux users are let to themselves.
This is all fine and dandy as GNU/Linux users usually find they way around
pretty easily, but it would still be convenient if users could more simply
just dpkg that deb or apt-get orange onto their 'buntu boxen.

> The only way to ever become a Debian maintainer and positively affect
millions is to start.

**Intensity:** easy  
**Extent:** limited  
**Severity:** wishlist  
**Involves:** git-buildpackage, Open Build Service  
**Mentors:** [@kernc]



#### Telemetry and automatic bug submission
[task-telemetry]: #telemetry-and-automatic-bug-submission

> We would like to know _how_ our users use Orange, what widgets they
use most often; whether they experience any crashes and what are they.

> This task requires engineering of an opt-in telemetry and automatic
GitHub bug submission solution for when the application eventually
crashes.

**Intensity:** moderate  
**Extent:** broad  
**Severity:** important  
**Involves:** Qt, web back-end programming, GitHub API  
**Mentors:** [@kernc], [@VesnaT], [@ales-erjavec]



#### Export OWS to Python code
[task-export]: #export-ows-to-python-code

> Imagine analyzing some data in Orange. You build a model that you are satisfied
with, but you just want to make some final adjustments to your model in the code.
Unfortunately, there is currently no way to export widgets' functionality and the
built OWS workscheme into the underlying Python code (think of IPython Notebook's
`--to script`).

> It'd be useful if we could transparently export (linearize) Orange workflow
schemes into raw Python code one could further edit and run as Python script.

> Note, the mentors have no idea how this could be done. They just wish it was.

**Intensity:** hard  
**Extent:** broad  
**Severity:** wishlist  
**Involves:** Python  
**Mentors:** [@kernc]