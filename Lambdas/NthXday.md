# NthXday

## Description

Given a date, a weekday (1=Sunday, 7=Saturday, returns the nth (1-5) weekday of the month.

## Formula

```excel
=LAMBDA(date, day_of_week, nth_occurrence, 
  LET(
    first_day_of_month, EOMONTH(date,-1)+1, 
    first_day_of_week, first_day_of_month + MOD(day_of_week - WEEKDAY(first_day_of_month, 1), 7), 
    target_date, first_day_of_week + (nth_occurrence-1)*7, 
    month_check, MONTH(target_date) = MONTH(date), 
    IF(
      month_check, 
      target_date, 
      "Error"
    )
  )
)
```

