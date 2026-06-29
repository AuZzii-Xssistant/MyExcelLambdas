# DynamicRange

## Description

When you specify a range of one cell, a horizontal range (one row across multiple columns), or a vertical range (one column down multiple rows), this function can expand automatically to the last cell used.  Supply a range, the direction (1=down,0=across, 1 is the default) and the maximum number of cells to evaluate for the end (default is 1500).

## Formula

```excel
=LAMBDA(top_or_left,[direction],[max_size],
  LET(
    dir_b,IF(ISOMITTED(direction)=TRUE,1,direction),
    max_size_b,IF(ISOMITTED(max_size)=TRUE,1000,max_size),
    vertical_max_range,OFFSET(top_or_left,0,0,max_size_b,1),
    horizontal_max_range,OFFSET(top_or_left,0,0,1,max_size_b),
    IF(dir_b=1,
      OFFSET(top_or_left,0,0,MAX(COUNTA(vertical_max_range),1),COLUMNS(top_or_left)),
      OFFSET(top_or_left,0,0,ROWS(top_or_left),MAX(COUNTA(horizontal_max_range),1))
    )
  )
)
```

