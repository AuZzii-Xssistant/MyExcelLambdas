# ShortenText

## Description

Allows you to shorten a text string to a maximum number of characters, with an optional text string to add when shortened (i.e. "…").

## Formula

```excel
=LAMBDA(txt,max_len,[shorten_chars],
  LET(
    shorten_chars2,IF(ISOMITTED(shorten_chars),"...",shorten_chars),
    IF(LEN(txt)>max_len,
      MID(txt,1,max_len) & shorten_chars2,
      txt
    )
  )
)
```

