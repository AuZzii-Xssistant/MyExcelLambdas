# TopBottomValues

## Description

Returns the top or bottom n values of an array of values.

## Formula

```excel
=LAMBDA(vals,n,[top_or_bottom], LET(tob,IF(ISOMITTED(top_or_bottom)=TRUE,1,top_or_bottom),IF(tob=1,LARGE(vals, SEQUENCE(n)),SMALL(vals, SEQUENCE(n)))))
```

