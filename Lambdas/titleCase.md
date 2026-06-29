# titleCase

## Description

Converts text or array of text to Title Case by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange,
  MAP(inputRange,
    LAMBDA(text,
      LET(
        words, TOCOL(TEXTSPLIT(Sanitize(text), " "), 1),
        TEXTJOIN(" ", TRUE,
          MAP(words, LAMBDA(w, UPPER(LEFT(w,1)) & LOWER(MID(w,2,LEN(w)))))
        )
      )
    )
  )
)
```

