Use in place of the built-in PERCENTSUM aggregation to avoid tiny errors that can be introduced by floating point math.

This aggregator calculates the result by using the BigDecimal add and divide methods. It changes the column binding data type to DECIMAL, although you can change it to something else after.

This is a running aggregation, which means you should it on the same grouping level as its source values.