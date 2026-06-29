# SplitFill

## Description

Given a list of delimited text strings, this will split each line into a spilling array across as well as down for the entire list.

## Formula

```excel
=LAMBDA(rng,dc,TEXTSPLIT(TEXTJOIN("|",TRUE,rng),dc,"|",,,""))
```

