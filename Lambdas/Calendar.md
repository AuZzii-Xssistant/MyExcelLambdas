# Calendar

## Description

Returns a 2D spilled array of calendar dates for a given year and month

## Formula

```excel
=LAMBDA(year_val,month_val,LET(INPUT,DATE(year_val,month_val,1), 
    A, EXPAND(TEXT(SEQUENCE(7),"ddd"),6+WEEKDAY(INPUT,1),,""), 
    B, DAY(SEQUENCE(EOMONTH(INPUT,0)-INPUT+1,,INPUT)), 
    C, EXPAND(VSTACK(UPPER(TEXT(INPUT,"MMMM")),year_val),7,,""), 
    D, WRAPROWS(VSTACK(C,A,B),7,""),D))
```

