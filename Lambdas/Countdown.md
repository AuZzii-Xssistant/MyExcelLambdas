# Countdown

## Description

Returns a text string countdown as the different between two date/times.  The end date/time is required, but the start date/time is optional (NOW() is used if omitted).

## Formula

```excel
=LAMBDA(target_date,[start_date],
  LET(
    now,IF(ISOMITTED(start_date)=TRUE,NOW(),start_date),
    time_diff, target_date-now,
    years, INT(time_diff/365),
    months, INT(MOD(time_diff,365)/30),
    weeks, INT(MOD(time_diff,30)/7),
    days, INT(MOD(time_diff,7)),
    hours, INT(MOD(time_diff*24,24)),
    minutes, INT(MOD(time_diff*24*60,60)),
    seconds, INT(MOD(time_diff*24*60*60,60)),
    CONCATENATE(
      IF(years>0,TEXT(years,"0")&" yr ",""),
      IF(months>0,TEXT(months,"0")&" mo ",""),
      IF(weeks>0,TEXT(weeks,"0")&" wk ",""),
      IF(days>0,TEXT(days,"0")&" d ",""),
      IF(hours>0,TEXT(hours,"0")&" hr ",""),
      IF(minutes>0,TEXT(minutes,"0")&" min ",""),
      IF(seconds>0,TEXT(seconds,"0")&" sec ","")
    )
  )
)
```

