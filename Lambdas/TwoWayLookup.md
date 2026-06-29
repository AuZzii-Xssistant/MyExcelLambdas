# TwoWayLookup

## Description

Returns a value from a 2D array based on vertical (column) and horizontal (row) coordinates.  The horizontal coordinates generally represent a header row value.

## Formula

```excel
=LAMBDA(Array,Vertical_Selection,Vertical_Array,Horizontal_Selection,Horizontal_Array,INDEX(Array,MATCH(Vertical_Selection,Vertical_Array,0),MATCH(Horizontal_Selection,Horizontal_Array,0)))
```

