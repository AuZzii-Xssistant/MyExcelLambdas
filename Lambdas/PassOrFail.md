# PassOrFail

## Description

Calculates a letter grade given a numeric score (0 to 100) using an A/B/C/D/F scale.

## Formula

```excel
=LAMBDA(grade,
  IFS(grade>=90,"A",grade>=80,"B",grade>=70,"C",grade>=60,"D",grade>=0,"F")
)
```

