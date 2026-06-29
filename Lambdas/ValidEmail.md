# ValidEmail

## Description

Evaluates whether a supplied email address is in the valid format, returning TRUE or FALSE.

## Formula

```excel
=LAMBDA(email_address,
  LET(
    pattern,"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+.[A-Z|a-z]{2,}\b",
    reg_match,REGEXEXTRACT(email_address,pattern,0),
    NOT(ISERROR(reg_match))
  )
)
```

