# QrCode

## Description

Returns a QR code for a URL, with options for size (px), color, and an icon URL.

## Formula

```excel
=LAMBDA(url,[size],[color],[icon_url],
  LET(
    size_b,IF(ISOMITTED(size)=TRUE,200,size),
    color_b,IF(ISOMITTED(color)=TRUE,"",color),
    icon_url_b,IF(ISOMITTED(icon_url),"",icon_url),
    IMAGE("https://quickchart.io/qr?text="&ENCODEURL(url)&"&size="&size_b&IF(color_b="","","&dark="&color_b)&IF(icon_url_b="","","&centerImageUrl="&ENCODEURL(icon_url_b)))
  )
)
```

