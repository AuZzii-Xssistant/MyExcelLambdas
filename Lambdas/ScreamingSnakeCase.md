# ScreamingSnakeCase

## Description

Converts text or array of text to SCREAMING_SNAKE_CASE by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange,
  MAP(inputRange,
    LAMBDA(text,
      UPPER(SUBSTITUTE(Sanitize(text), " ", "_"))
    )
  )
)
```

