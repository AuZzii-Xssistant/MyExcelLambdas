# MinMax

## Description

Ensures a value is between a minimum and a maximum - similar to combining FLOOR and CEILING.

## Formula

```excel
=LAMBDA(val,val_min,val_max
  IFS(val>val_max,val_max,val<val_min,val_min,TRUE,val)
)
```

