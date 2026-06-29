# Eoquarter

## Description

Returns the end of the quarter for a given date based on a standard calendar.

## Formula

```excel
=LAMBDA(date,
  LET(
    month, MONTH(date),
    quarter_end_month, CHOOSE(INT((month-1)/3)+1,3,6,9,12),
    DATE(YEAR(date),quarter_end_month,DAY(EOMONTH(DATE(YEAR(date),quarter_end_month,1),0)))
  )
)
```

