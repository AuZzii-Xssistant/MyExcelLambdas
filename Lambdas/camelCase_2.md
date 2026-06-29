# camelCase

## Description

Converts text or array of text to camelCase by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange,
  MAP(inputRange,
    LAMBDA(text,
      LET(
        trimmed, Sanitize(text),
        words, TOCOL(TEXTSPLIT(trimmed," "),1),
        firstWord, INDEX(words,1),
        restWords, IF(COUNTA(words)>1, DROP(words,1), SEQUENCE(0)),
        capitalized, IF(
          COUNTA(words)>1,
          TEXTJOIN("", TRUE, MAP(restWords, LAMBDA(w, UPPER(LEFT(w,1)) & LOWER(MID(w,2,LEN(w)))) )),
          ""
        ),
        LOWER(firstWord) & capitalized
      )
    )
  )
)
```

