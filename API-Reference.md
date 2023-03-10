## BinomialDist  
```python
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
  
```python
plot_dist()
```  
Plot the probability distribution for a binomial distribution  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  
 
&nbsp;  

```python
plot_pmf(k: int)
```  
Plot the binomial distribution with the probability mass function at k highlighted    
> **Parameters:**  
> k (_int_): number of successes  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with probability mass function at k highlighted  

&nbsp;  

```python
plot_cum_p(k: int)
```    
Plot the binomial distribution with the cumulative probability at k highlighted  
> **Parameters:**  
> k (_int_): number of successes    
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with cumulative probability at k highlighted  
  
&nbsp; 

## PoissonDist
```python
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
```python
plot_dist()
```    
Plot the probability distribution for a Poisson distribution  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```python
plot_pmf(k: int)
```  
Plot the Poisson distribution with the probability mass function at k highlighted  
> **Parameters:**  
> k (_int_): number of successes    
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with probability mass function at k highlighted  

&nbsp; 

```python
plot_cum_p(k: int)
```  
Plot the poisson distribution with the cumulative probability at k highlighted    
> **Parameters:**  
> k (_int_): number of successes  
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with cumulative probability at k highlighted  

&nbsp; 

## NormalDist
```python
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
```python
plot_dist()
```
Plot the probability distribution for a normal distribution
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```python
plot_pdf(x: float)
```  
Plot the normal distribution with probability density function at x highlighted    
> **Parameters:**  
> x (_float_): value of x     
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with probability density function at x highlighted  

&nbsp; 

```python
plot_cum_p(x: float)
```  
Plot the normal distribution with cumulative probability at x highlighted   
> **Parameters:**  
> x (_float_): value of x     
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with cumulative probability at x highlighted  

&nbsp; 

## StudentTDist
```python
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
```python
plot_dist()
```    
Plot the probability distribution for a Student's t-distribution
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution  

&nbsp; 

```python
plot_pdf(x: float)
```  
Plot the Student's t distribution with probability density function at x highlighted    
> **Parameters:**  
> x (_float_): value of x   
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with probability density function at x highlighted

&nbsp; 

```python
plot_cum_p(x: float)
```  
Plot the Student's t distribution with cumulative probability at x highlighted   
> **Parameters:**  
> x (_float_): value of x 
> **Returns:**  
> _plotly.graph_objects.Figure_ - Plot of the distribution with cumulative probability at x highlighted  