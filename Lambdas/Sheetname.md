# Sheetname

## Description

This will return the sheet name.

## Formula

```excel
=LAMBDA(
  LET(
    sheet_name, MID(CELL("filename",A1),FIND("]",CELL("filename",A1))+1,255),
    sheet_name
  )
)
```

