# Sanitize

## Description

Converts text or array of text  by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
= LAMBDA(text,
   LET(
     lower, LOWER(text),
     chars, MID(lower, SEQUENCE(LEN(lower)), 1),
     valid, IF(
       (CODE(chars)>=48)*(CODE(chars)<=57) +
       (CODE(chars)>=65)*(CODE(chars)<=90) +
       (CODE(chars)>=97)*(CODE(chars)<=122) +
       (chars=" "),
       chars, ""
     ),
     cleaned, TEXTJOIN("", TRUE, valid),
     TRIM(cleaned)
   )
)
```

