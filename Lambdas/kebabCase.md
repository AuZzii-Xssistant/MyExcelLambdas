# kebabCase

## Description

Converts text or array of text to kebab-case by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange,
  MAP(inputRange,
    LAMBDA(text,
      SUBSTITUTE(Sanitize(text), " ", "-")
    )
  )
)
```

