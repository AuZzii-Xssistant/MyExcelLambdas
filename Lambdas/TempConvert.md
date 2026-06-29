# TempConvert

## Description

Converts temperature between Fahrenheit and Celsius when you supply a temperature and an optional F to convert to Fahrenheit or C to convert to Celsius.  If omitted, the default is to convert to Fahrenheit.

## Formula

```excel
=LAMBDA(temp, [unit],
  LET(
    unit_b,IF(ISOMITTED(unit)=TRUE,"f",unit),
    conv, IF(LOWER(unit_b)="f", (temp*9/5)+32, (temp-32)*5/9),
    conv
  )
)
```

