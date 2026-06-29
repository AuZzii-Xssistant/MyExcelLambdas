# Countdown

## Description

Returns a text string countdown as the different between two date/times.  The end date/time is required, but the start date/time is optional (TODAY() is used if omitted).

## Formula

```excel
=LAMBDA(target_date,[start_date],
  LET(
    start, IF(ISOMITTED(start_date), TODAY(), start_date),
    years, DATEDIF(start, target_date, "Y"),
    months, DATEDIF(start, target_date, "YM"),
    interim_date, EDATE(start, years*12 + months),
    days_total, target_date - interim_date,
    weeks, INT(days_total / 7),
    days, MOD(days_total, 7),
    TEXTJOIN(" ", TRUE,
      IF(years>0, years & " yr", ""),
      IF(months>0, months & " mo", ""),
      IF(weeks>0, weeks & " wk", ""),
      IF(days>0, days & " d", "")
    )
  )
)
```

