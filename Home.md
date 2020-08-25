# Time Series Analysis for Branded Consumer Goods

A central problem for a branded consumer goods company is to understand and apply the dynamics that drive sales of its product ranges. A company with a good understanding of elements such as price elasticity (how sales change with price and promotional offers), seasonal and temperature effects (ice-cream sales go up dramatically with temperature, coffee sales less so), placement (securing Gondola End space in stores), marketing efforts (ATL and BTL activity) and competitive effects (how sales are affected by the presence and price of alternatives: either other brands, or others from the same range), will easily outmanouevre rivals who lack a similar understanding.

Sometimes, we might have access to privileged information: data from consumer research or well-controlled experiments. More often, we only have a time series of sales for a product, while all the above attributes - plus many others, recorded or not - change about it. 

So, our central problem is to take a time series of sales like this:

And work out what factors are influencing these patterns.

***

Note that the central problem is _not _ to predict future sales. This is helpful for some things (inventory management, avoiding waste, financial planning) but these are fairly minor advantages to have. It is gaining an understanding of the dynamics that is key, specially those elements: such as pricing and marketing activity, which are under control.

Therefore, we have limited interest in stepping through the standard time series techniques: moving averages, exponential smoothing, ARIMA methods and so on. Instead, we will use a framework that can encompass all these techniques as well as other more relevant ones, and express them in a unified language: the framework of State Space Models.

## A State Space Model

The basic idea of a state space model is that there 

