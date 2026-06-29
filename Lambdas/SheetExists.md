# SheetExists

## Description

Determines whether a sheet exists and if it does, it returns the order of the sheet within the file.  Note that any hidden sheets will still be returned if the name matches them.

## Formula

```excel
=LAMBDA(sheet_name, 
  LET(
    exists,ISREF(INDIRECT("'" & sheet_name & "'!A1")),
    IF(exists=TRUE,SHEET(sheet_name),0)
  )
)
```

