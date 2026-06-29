# camelCase

## Description

Converts text or array of text to camelCase by cleaning non-alphanumerics, trimming spaces, and capitalizing subsequent words. Ideal for generating code-friendly identifiers.

## Formula

```excel
=LAMBDA(inputRange, MAP(inputRange, LAMBDA(text, LET( lower,LOWER(text), cleaned, LET( chars,MID(lower,SEQUENCE(LEN(lower)),1), valid,IF( (CODE(chars)>=48)*(CODE(chars)<=57)+ (CODE(chars)>=65)*(CODE(chars)<=90)+ (CODE(chars)>=97)*(CODE(chars)<=122)+ (chars=" "), chars, "" ), TEXTJOIN("",TRUE,valid) ), trimmed,TRIM(cleaned), words,TOCOL(TEXTSPLIT(trimmed," "),1), firstWord,INDEX(words,1), restWords,IF(COUNTA(words)>1,DROP(words,1),SEQUENCE(0)), capitalized, IF( COUNTA(words)>1, TEXTJOIN( "", TRUE, MAP(restWords, LAMBDA(w,UPPER(LEFT(w,1))&LOWER(MID(w,2,LEN(w)))) ) ), "" ), camelCase,LOWER(firstWord)&capitalized, camelCase ) ) ) )
```

