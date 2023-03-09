## Installation
`!pip install stats-visual`

## Requirements
`numpy`  
`plotly`  
`scipy`  

## Example Usage  
```
from stats_visual import distribution
binom = distribution.BinomialDist(n=20, p=0.45)
binom.calc_cum_p(k=12)
```
<img src="https://github.com/supertypeai/stats_visual/blob/master/images/binomial_cum_p.png" alt="drawing" width="600"/>

## Demo notebook
https://colab.research.google.com/drive/1ulY7fWKu-n8gMntwvZZxZMoBTY_8pEKA?usp=sharing