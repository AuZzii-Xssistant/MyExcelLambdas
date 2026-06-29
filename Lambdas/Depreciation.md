# Depreciation

## Description

Calculates straight-line depreciation with a given cost, salvage value, and useful life.  Optionally, define whether to return the depreciation per period or the accumulated depreciation.  It rounds each period to 2 decimals and any rounding is applied to the last period in the spilled range.

## Formula

```excel
=LAMBDA(cost, salvage, life, [return_type],
  LET(
    return_type_b,IF(ISOMITTED(return_type)=TRUE,1,return_type),
    depreciation_per_period, ROUND((cost - salvage) / life,2),
    round_amt,(cost-salvage)-(depreciation_per_period * life),
    last_period,depreciation_per_period+round_amt,
    IF(
      life>1,
        VSTACK(SEQUENCE((life-1),1,1,IF(return_type_b=0,0,1)) * depreciation_per_period,IF(return_type_b=0,last_period,((depreciation_per_period*(life-1))+last_period))),
        last_period
    )
  )
)
```

