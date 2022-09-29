# matlib-py - n-dimensional data processing library.
a version of matlib libraries for python (oringinal in matlab)
## Error bar plot
Take an array up to 3 dimensions
First dimension is used to compute error bars. Second dimension is the x-axis, Third dimension is lines.

E.g.
`errorBarPlot( randn(400, 20, 3) )`

plots 3 lines of 20 points.

## Conditional plot
Works like scatter plot, to plot X values against Y values,
but implements sliding window binning, with quantiles.
Works well for data grouped by subjects, using within-subject quantiles.

# 
