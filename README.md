# What a London house price leaves out

In 2020, the median sale prices in Bromley and Tower Hamlets were just **£3,450 apart**. Yet the median floor area of homes sold in Bromley was 90 m², compared with 68 m² in Tower Hamlets.

![London map showing median prices per square metre. Tower Hamlets was £7,222 per square metre and Bromley £5,200.](docs/figure.png)

[Figures for all 33 areas (CSV)](docs/figure.csv) · [House price modelling notebook](price%20prediction%20models.ipynb) · [Sales data](Data/London%20Property%20Data/London_property.csv)

## Why the figures don’t divide neatly

The median sale price and the median floor area can come from two different homes. I divided the price of each home by its own floor area first, then took the median in each borough. By that measure, Tower Hamlets was **39% more expensive** than Bromley.

There’s a limit to the comparison. Each borough has a different mix of flats and houses. What would the same home cost on the other side of London?

## Putting a price on a home

The notebook asks how accurately you can predict a sale price from the property and its surroundings. I used **GeoPandas** to match homes to local deprivation scores and public transport access levels.

I set aside 30% of the records to test three models in **scikit-learn**. Linear regression gave me a starting point. A k-nearest neighbours model looked for similar properties, while a random forest allowed characteristics such as floor area and location to interact. I used mean squared error and R² to compare how well they predicted prices in the test set.

The map uses 50,434 cleaned sales, before the extra geographic joins. Bin Chi, Adam Dennett, Thomas Oléron-Evans and Robin Morphet at UCL matched HM Land Registry sales to domestic energy performance certificates.

Contains National Statistics data © Crown copyright and database right 2012. Contains Ordnance Survey data © Crown copyright and database right 2012.
