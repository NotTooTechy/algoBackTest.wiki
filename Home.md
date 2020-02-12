# Welcome to the algoBackTest wiki!

I created tool to help me with algorithmic trading. It is done in the way that provides better understanding of created trading strategies.
Plotly gives in browser graph that enables the user to easily improve stragety. It shows on the graph buy and sell points.
* download data using https://www.alphavantage.co/, requires api key, which is free!!
* create strategy
* prints trading log, buy price, sell price, and profit
* using plotly outputs graph to html file, which dynamic web page that shows buy, and sell points, and other relevant data.


## Usage
Download data to csv:

> _python alpha.py bbd-b.to_

> _python alpha.py fb_

***

## Print data and output graph(optional)

> python backtest.py ticker=bbd-b.to avg1=6 graph

*avg1 - moving average

## Run sanity and find the best params
> python backtest.py ticker=bbd-b.to sanity