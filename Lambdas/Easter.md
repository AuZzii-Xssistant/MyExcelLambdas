# Easter

## Description

Calculates the date for Easter for a given year (or range of years).

## Formula

```excel
=LAMBDA(yr,
 FLOOR("5/"&DAY(MINUTE(yr/38)/2+56)&"/"&yr,7)-34.
)
```

