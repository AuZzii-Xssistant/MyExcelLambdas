# CellCorner

## Description

Returns the cell address from the corner of a supplied range (1=top-left, 2=top-right, 3=bottom-left, 4=bottom-right).

## Formula

```excel
=LAMBDA(range,corner,   LET(     rw, IF(OR(corner=1,corner=2),ROW(OFFSET(range,0,0,1,1)),ROW(OFFSET(range,ROWS(range)-1,0,1,1))),      cl, IF(OR(corner=1,corner=3),COLUMN(OFFSET(range,0,0,1,1)),COLUMN(OFFSET(range,0,COLUMNS(range)-1,1,1))),     address, ADDRESS(rw,cl,4),      address   ) )
```

