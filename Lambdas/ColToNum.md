# ColToNum

## Description

Returns the column number when a column letter is supplied.

## Formula

```excel
=LAMBDA(col,   LET(     top_left, ADDRESS(1,COLUMN(INDIRECT(col&1)),4),     COLUMN(INDIRECT(top_left))   ) )
```

