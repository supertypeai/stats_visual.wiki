## Installation
```python
!pip install stats-visual
```

## Requirements
```python
numpy 
plotly  
scipy  
```

## Example Usage  
```python
from stats_visual import distribution
binom = distribution.BinomialDist(n=20, p=0.45)
binom.plot_cum_p(k=12)
```
<img src="https://github.com/supertypeai/stats_visual/blob/master/images/binomial_cum_p.png" alt="drawing" width="800"/>

## Demo Notebook
https://colab.research.google.com/drive/1ulY7fWKu-n8gMntwvZZxZMoBTY_8pEKA?usp=sharing