# DateHeaders

## Description

Returns a horizontal (columns) list of date headers for a specified number of months, and an optional start date (TODAY() is used if omitted).

## Formula

```excel
=LAMBDA(month_count,[date_start],
  LET(
  date_start2,IF(ISOMITTED(date_start)=TRUE,TODAY(),date_start),
  EOMONTH(date_start2,SEQUENCE(1,month_count,0))
  )
)
```

