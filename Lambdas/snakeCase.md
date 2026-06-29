# snakeCase

## Description

Converts text or array of text to snake_case by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange,
   MAP(inputRange,
     LAMBDA(text,
         LET(
             lower, LOWER(text),
             cleaned,
                 LET(
                     chars, MID(lower, SEQUENCE(LEN(lower)), 1),
                     valid, IF(
                         (CODE(chars)>=48)*(CODE(chars)<=57)+(CODE(chars)>=65)*(CODE(chars)<=90)+(CODE(chars)>=97)*(CODE(chars)<=122)+(chars=" "),
                         chars,
                         ""
                     ),
                     TEXTJOIN("", TRUE, valid)
                 ),
             trimmed, TRIM(cleaned),
             snake_case, SUBSTITUTE(trimmed, " ", "_"),
             snake_case
         )
     )
   )
 )
```

