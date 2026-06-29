# ValidSheetname

## Description

Determines whether a sheet name is valid (31 characters or less, excludes restricted characters, does not start with an apostrophe, and is not "History").

## Formula

```excel
=LAMBDA(sheet_name,
  LET(
    max_length, 31, 
    invalid_chars, {"/", "\", ":", "*", "?", "[", "]"}, 
    LEN(sheet_name) <= max_length 
      * (MID(sheet_name,1,1)<>"'")
      * (COUNT(FIND(invalid_chars,sheet_name))<1)
      * (sheet_name<>"History")
  )
)
```

