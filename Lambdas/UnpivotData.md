# UnpivotData

## Description

Unpivots a data set with parameters supporting a variable number of  header rows and header columns.

## Formula

```excel
=LAMBDA(data_range,header_row_ct,header_column_ct,[pivot_header_range],LET(row_ct, ROWS(data_range), column_ct, COLUMNS(data_range), data_row_ct, row_ct - header_row_ct, data_column_ct, column_ct - header_column_ct, pivot_headers, IF(ISOMITTED(pivot_header_range) = TRUE, CHOOSECOLS({""}, MOD(SEQUENCE((header_row_ct + 1), , 0), 1) + 1), TOROW(INDEX(TOROW(pivot_header_range), SEQUENCE(header_column_ct + 1)))), VSTACK(HSTACK(OFFSET(data_range, (header_row_ct - 1), 0, 1, header_column_ct), pivot_headers), HSTACK(CHOOSEROWS(OFFSET(data_range, header_row_ct, 0, (data_row_ct), header_column_ct), MOD(SEQUENCE(data_row_ct * data_column_ct, , 0), data_row_ct) + 1), WRAPCOLS(DROP(REDUCE("", OFFSET(data_range, 0, header_column_ct, header_row_ct, data_column_ct), LAMBDA(a,v, VSTACK(a, EXPAND(v, data_row_ct, , v)))), 1), (data_row_ct * data_column_ct)), TOCOL(OFFSET(data_range, header_row_ct, header_column_ct, (data_row_ct), data_column_ct), 0, 1)))))
```

