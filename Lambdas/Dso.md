# Dso

## Description

Calculates DSO given credit sales, beginning accounts receivable, and ending accounts receivable values.

## Formula

```excel
=LAMBDA(annual_credit_sales,beg_ar,end_ar, (((beg_ar+end_ar)/2)/annual_credit_sales)*365)
```

