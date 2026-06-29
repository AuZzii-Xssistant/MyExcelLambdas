# ValidPhoneNumber

## Description

Evaluates whether a phone number is in the valid format, returning TRUE or FALSE.  Supports unformatted or with dash/period delimiters, and international codes.

## Formula

```excel
=LAMBDA(ph,
  LET(
    pattern,"^(\+\d{1,2}\s?)?\(?\d{3}\)?[\s.-]?\d{3}[\s.-]?\d{4}$",
    reg_match,REGEXEXTRACT(ph,pattern,0),
    NOT(ISERROR(reg_match))
  )
)
```

