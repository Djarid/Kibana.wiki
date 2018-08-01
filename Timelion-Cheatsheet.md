`.es(index=myindex*, timefield=eventtime, metric=count, split=host:10).lines(fill=1, width=1).mvavg(window=5m)`

Top level function

| Function   |Type       |Purpose                                                        |Comment                       |
| -----------|-----------|---------------------------------------------------------------|------------------------------|
| .es()      |Data Source|Pull data from an Elasticsearch instance                       |<see .es() parameters         |
| .label()   |Visuals    |Change the label of the series. %s references existing label   |label, regex                  |
| .legend()  |Visuals    |Set the position and style of the legend on the plot           |position, columns             |
| .lines()   |Visuals    |Show the seriesList as lines                                   |width, fill, stack,show, steps|
| .log()     |Maths      |Return the logarithm value of each value in the series list    |base                          |
| .max()     |Stats      |Maximum values of one or more series                           |value                         |
| .min()     |Stats      |Minimum values of one or more series                           |value                         |
| .multiply()|Maths      |Multiply the values of one or more series                      |multiplier                    |
| .mvavg()   |Stats      |Calculate the moving average over a given window               |window, position              |
| .mvstd()   |Stats      |Calculate the moving standard deviation over a given window    |window                        |
| .plus()    |Maths      |Adds the value of more or more series to each position         |term                          |
| .points()  |Visual     |Show the series as points                                      |radius, weight, fill, fillColor, symbol, show|