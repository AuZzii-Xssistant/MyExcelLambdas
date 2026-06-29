# Anniversaries

## Description

Returns a list of annual anniversary dates with a specified start date and the number of years.

## Formula

```excel
=LAMBDA(date_start,year_count,
  DATE(SEQUENCE(year_count,1,YEAR(date_start)),MONTH(date_start),DAY(date_start))
)
```

