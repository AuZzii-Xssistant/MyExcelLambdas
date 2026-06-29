# Indirect

## Description

Simplifies using the INDIRECT function.  Column and/or row are required (one can be blank for full column/row references).  Sheet, file name, and file folder path are optional parameters and this function will handle the special folder, file, and sheet characters conditionally.

## Formula

```excel
=LAMBDA(col,rw,[sht],[fil],[foldr],
  LET(
    foldr_b,IF(ISOMITTED(foldr)=TRUE,"",IF(foldr<>"","'"&foldr,"")),
    fil_b,IF(ISOMITTED(fil)=TRUE,"",IF(fil<>"",IF(foldr_b="","'["&fil&"]","["&fil&"]"),"")),
    sht_b,IF(ISOMITTED(sht)=TRUE,"",IF(sht<>"",IF(fil="","'"&sht&"'!",sht&"'!"),"")),
    INDIRECT(foldr_b&fil_b&sht_b&col&rw)
  )
)
```

