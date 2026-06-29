# Ordinal

## Description

With a given number (or range of numbers), this will return the ordinal number format (i.e. 1 = 1st, 2 = 2nd, 3 = 3rd, etc.).

## Formula

```excel
=LAMBDA(numbr,
  LET(
    ones, MOD(numbr,10), 
    teens, MOD(FLOOR(numbr/10,1),10), 
    suffix, 
      IF(ones=1,
         IF(teens=1,"th","st"),
         IF(ones=2,
            IF(teens=1,"th","nd"),
            IF(ones=3,
               IF(teens=1,"th","rd"),
               "th"))),
    TEXT(numbr,"0")&suffix
  )
)
```

