# ValidRangename

## Description

Determines whether a range name is valid (255 characters or less, includes only letters, numbers, underscores, or periods, and starts with a letter or underscore).

## Formula

```excel
=LAMBDA(range_name,
  LET(
    max_length, 255,
    first_char, MID(range_name,1,1),
    valid_chars, {"a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z", "A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z", "0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "0", "_", "."},
    valid_first_chars, {"a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z", "A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z", "_"},
    LEN(range_name) <= max_length 
      * (COUNT(FIND(valid_chars,MID(range_name,SEQUENCE(LEN(range_name)),1)))=LEN(range_name))
      * (COUNT(FIND(valid_first_chars,first_char))=1)
  )
)
```

