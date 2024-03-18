Use in place of the built-in MOVINGAVE aggregation to avoid tiny errors that can be introduced by floating point math.

This aggregator calculates the result by using the BigDecimal sum and divide methods.  It changes the column binding data type to DECIMAL, although you can change it to something else after.

An additional parameter is Window, which is an expression that returns an integer value which must be greater than zero.  It is expected that the Window expression will return the same value for every data row.

