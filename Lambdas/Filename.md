# Filename

## Description

This will return the file name (with the file extention and without the folder path).

## Formula

```excel
=LAMBDA(
  LET(
    full_file_name, CELL("filename",A1), 
    file_name_with_extension, RIGHT(full_file_name, LEN(full_file_name)-FIND("[",full_file_name)),
    file_name, LEFT(file_name_with_extension, FIND(".",file_name_with_extension)-1),
    file_name
  )
)
```

