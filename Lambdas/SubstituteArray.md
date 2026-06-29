# SubstituteArray

## Description

Given a text string (or array of text strings), this will leverage an array of find/replace values and return values with all the find/replace sets applied.

## Formula

```excel
=LAMBDA(Text_to_Change,Substitution_Table,
LET( A,      " "&Text_to_Change&" ",
     B,      TRIM(Substitution_Table),
     Prefix, {"-","""","'"," "},
     Suffix, {"-","""","'"," ",".",",",":",";","=","?","!"},
     Frm_1,  TOCOL(Prefix & TOCOL(CHOOSECOLS(B, 1) & Suffix)),
     Frm_2,  VSTACK(UPPER(Frm_1), LOWER(Frm_1), PROPER(Frm_1)),
     To_1,   TOCOL(Prefix & TOCOL(CHOOSECOLS(B, 2) & Suffix)),
     To_2,   VSTACK(UPPER(To_1), LOWER(To_1), PROPER(To_1)),
     Output, REDUCE(A, SEQUENCE(ROWS(To_2)), LAMBDA(X,Y,
             SUBSTITUTE(X, INDEX(Frm_2, Y), INDEX(To_2, Y)))),
     TRIM(Output)))
```

