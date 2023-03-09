## BinomialDist  
```
class stats_visual.distribution.BinomialDist(n: int, p: float)
```   
Binomial distribution class for plotting probability distribution and calculating probability mass function/ cumulative probability
***
**Parameters:**   
n (_int_): number of trials  
p (_float)_: probability of success  
***
**Attributes:**  
n (_int_): number of trials  
p (_float_): probability of success  
***
**Methods:**  
  
```
plot_dist()
```  
Plot the probability distribution for a binomial distribution  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  
 
&nbsp;  

```
calc_pmf(k: int, plot: bool = True)
```  
Calculate the probability mass function for a binomial distribution and optionally plot the distribution  
> **Parameters:**  
> k (_int_): number of successes  
> plot (_bool, optional_): If True, return a plot of the distribution with probability mass function at k highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with probability mass function at k highlighted (plot is True) or probability mass function at k (plot is False)  

&nbsp;  

```
calc_cum_p(k: int, plot: bool = True)
```    
Calculate the cumulative probability for a binomial distribution and optionally plot the distribution  
> **Parameters:**  
> k (_int_): number of successes  
> plot (_bool, optional)_: If True, return a plot of the distribution with cumulative probability at k highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with cumulative probability at k highlighted (plot is True) or cumulative probability at k (plot is False)  
  
&nbsp; 

## PoissonDist
```
class stats_visual.distribution.PoissonDist(mu: int)
```  
Poisson distribution class for plotting probability distribution and calculating probability mass function/ cumulative probability
***
**Parameters:**   
mu (_int_): mean number of occurences over a given interval 
***
**Attributes:**  
mu (_int_): mean number of occurences over a given interval 
***
**Methods:**  
```
plot_dist()
```    
Plot the probability distribution for a Poisson distribution  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```
calc_pmf(k: int, plot: bool = True)
```  
Calculate the probability mass function for a Poisson distribution and optionally plot the distribution  
> **Parameters:**  
> k (_int_): number of successes  
> plot (_bool, optional_): If True, return a plot of the distribution with probability mass function at k highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with probability mass function at k highlighted (plot is True) or probability mass function at k (plot is False)

&nbsp; 

```
calc_cum_p(k: int, plot: bool = True)
```  
Calculate the cumulative probability for a Poisson distribution and optionally plot the distribution  
> **Parameters:**  
> k (_int_): number of successes  
> plot (_bool, optional)_: If True, return a plot of the distribution with cumulative probability at k highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with cumulative probability at k highlighted (plot is True) or cumulative probability at k (plot is False) 

&nbsp; 

## NormalDist
```
class stats_visual.distribution.NormalDist(mu: float, sigma: float)
```  
Normal distribution class for plotting probability distribution and calculating probability density function/ cumulative probability
***
**Parameters:**   
mu (_float_): mean of the distribution
sigma (_float_): standard deviation of the distribution  
***
**Attributes:**  
mu (_float_): mean of the distribution
sigma (_float_): standard deviation of the distribution  
***
**Methods:**  
```
plot_dist()
```  
Plot the probability distribution for a normal distribution
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```
calc_pdf(x: float, plot: bool = True)
```  
Calculate the probability density function for a normal distribution and optionally plot the distribution    
> **Parameters:**  
> x (_float_): value of x   
> plot (_bool, optional_): If True, return a plot of the distribution with probability density function at k highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with probability density function at x highlighted (plot is True) or probability mass function at x (plot is False)

&nbsp; 

```
calc_cum_p(x: float, plot: bool = True)
```  
Calculate the cumulative probability for a normal distribution and optionally plot the distribution  
> **Parameters:**  
> x (_float_): value of x   
> plot (_bool, optional)_: If True, return a plot of the distribution with cumulative probability at x highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with cumulative probability at x highlighted (plot is True) or cumulative probability at x (plot is False)  

&nbsp; 

## StudentTDist
```
class stats_visual.distribution.StudentTDist(df: int)
```  
Student's t-distribution class for plotting probability distribution and calculating probability density function/ cumulative probability
***
**Parameters:**   
df (_int_): degree of freedom  
***
**Attributes:**  
df (_int_): degree of freedom  
***
**Methods:**  
```
plot_dist()
```    
Plot the probability distribution for a Student's t-distribution
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```
calc_pdf(x: float, plot: bool = True)
```  
Calculate the probability density function for a Student's t-distribution and optionally plot the distribution    
> **Parameters:**  
> x (_float_): value of x   
> plot (_bool, optional_): If True, return a plot of the distribution with probability density function at x highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with probability density function at x highlighted (plot is True) or probability mass function at x (plot is False)

&nbsp; 

```
calc_cum_p(x: float, plot: bool = True)
```  
Calculate the cumulative probability for a Student's t-distribution and optionally plot the distribution  
> **Parameters:**  
> x (_float_): value of x 
> plot (_bool, optional)_: If True, return a plot of the distribution with cumulative probability at x highlighted. Defaults to True.  
> **Returns:**  
> _plotly.graph_objects.Figure or float_ - Plot of the distribution with cumulative probability at x highlighted (plot is True) or cumulative probability at x (plot is False)  