> This Wiki page contains instructions specific to members of Supertype Fellowship.

## [Supertype Fellowship's](https://fellowship.supertype.ai/) ___ Challenge
  
The objective of this challenge is to apply various skills such as object-oriented programming (OOP), visualization, statistics, and code documentation. OOP is important as many of the Python data science/ machine libraries are written using the OOP approach. Visualization and statistics are indispensable skills for anyone interested in working with data. Code documentation is essential to ensure that other developers or users can understand your code. By completing this challenge, you will have made a valuable contribution to an open-source project!

To successfully complete this Challenge and obtain the corresponding badges, you must submit a Pull Request to this repository that accomplishes one of the goals below:
* Improve the capability of the [distribution module](https://github.com/supertypeai/stats_visual/blob/master/stats_visual/distribution.py) (see examples below)
* Fix a bug within the current implementation

Here are some ideas that can improve the capability of the distribution module:  
* Implement a new class of distribution (e.g. Geometric or Chi-square distribution). Please refer to the existing classes, depending on whether the new class is a discrete or continuous distribution, as they would have similar implementations. You don't have to implement all of the methods for the new class, but try to follow the order of the current implementation, as later methods depend on the earlier methods.
> E.g. to make a new class of Geometric distribution, we can start by implementing `__init__`, `_calc_x_limit`, and `_calc_pmf` as these methods are necessary to successfully initiate the new class. Next, we can add the `@property` decorator along with the `setter` method to the attributes of the class. After that, we can continue with implementing `plot_dist`, `plot_pmf`, `_calc_cum_p`, and `plot_cum_p` in the corresponding order.


* Implement a new method to the existing classes such as calculating the right-tailed cumulative probability, P(X > x), or calculating the cumulative probability between two points, P(x<sub>1</sub> < X < x<sub>2</sub>). Ideally, the preferred implementation for the new method would be in the parent class (`_DiscreteDist` or `_ContinuousDist`), so that the new method can be inherited by all of the child classes. However, if you are unable to implement the new method in the parent class, it is acceptable to first implement the new method in one of the child classes as we (the community) can refactor the code afterward.

Note: Please create an issue first before starting any work to avoid working on a duplicated task and get some guidance from your mentor. If necessary, you can request a specific task from your mentor.

## Additional Resources
The following resources might help you to complete the challenge:
* [Python OOP tutorial by Programiz](https://www.programiz.com/python-programming) (under Object & Class section)
* [Plotly documentation](https://plotly.com/python/)
* [Statistical distributions available on Scipy](https://docs.scipy.org/doc/scipy/reference/stats.html#probability-distributions)
* [Statskingdom distribution calculator](https://www.statskingdom.com/distribution-calculator.html) (similar project implemented on a website)