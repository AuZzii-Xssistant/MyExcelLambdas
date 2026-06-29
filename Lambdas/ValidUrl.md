# ValidUrl

## Description

Evaluates whether a website URL is in the valid format, returning TRUE or FALSE.

## Formula

```excel
=LAMBDA(url,
  LET(
    pattern,"https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()!@:%_\+.~#?&\/\/=]*)",
    reg_match,REGEXEXTRACT(url,pattern,0),
    NOT(ISERROR(reg_match))
  )
)
```

