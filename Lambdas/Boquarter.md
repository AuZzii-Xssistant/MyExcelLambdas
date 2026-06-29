# Boquarter

## Description

Returns the beginning of the quarter for a given date based on a standard calendar.

## Formula

```excel
=LAMBDA(date,
  LET(
    month, MONTH(date),
    quarter_start_month, CHOOSE(INT((month-1)/3)+1,1,4,7,10),
    DATE(YEAR(date),quarter_start_month,1)
  )
)
```

