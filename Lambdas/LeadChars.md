# LeadChars

## Description

Fills in leading characters such that a value (usually numeric) meets a text length requirement (example for 7 required characters with leading zeroes, 105 would become 0000105).

## Formula

```excel
=LAMBDA(text_length,fill_char,cell_value,IF(LEN(cell_value)>=text_length,cell_value,REPT(fill_char,text_length-LEN(cell_value)))&cell_value)
```

