# NumToCol

## Description

Returns the column letter when a column number is supplied.

## Formula

```excel
=LAMBDA(col,   LET(     top_cell, ADDRESS(1,col,4),     SUBSTITUTE(top_cell,"1","")   ) )
```

