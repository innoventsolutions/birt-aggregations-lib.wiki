Use in place of the built-in RUNNINGSUM aggregation to avoid tiny errors that can be introduced by floating point math.

This aggregator calculates the result by using the BigDecimal add method. It changes the column binding data type to DECIMAL, although you can change it to something else after.
