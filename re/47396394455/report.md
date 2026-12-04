# reverse-box run 47396394455

- 样本: http://119.3.40.126/router_plugin_new_test/acc-lib.tar.gz
- sha256: 2acd1167f2602d7071a222e8ca3d7a9d4cf9e13338f1092beeb33cdaec28fd4e
- size: 13097
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: gzip compressed data, from Unix\012- , original size modulo 2^32 51200\012- data
```

## binwalk 扫描（前 60 行）
```
(未跑 binwalk)
```

## 7z 列表（前 60 行）
```

7-Zip 26.00 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-02-12
 64-bit locale=C.UTF-8 Threads:4 OPEN_MAX:65536, ASM

Scanning the drive for archives:
1 file, 13097 bytes (13 KiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = gzip
Headers Size = 10

----------
Path = sample
Size = 51200
Packed Size = 13097
Modified = 
Host OS = Unix
CRC = A1B5536B


7-Zip 26.00 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-02-12
 64-bit locale=C.UTF-8 Threads:4 OPEN_MAX:65536, ASM

Scanning the drive for archives:
1 file, 13097 bytes (13 KiB)

Extracting archive: sample.bin
--
Path = sample.bin
Type = gzip
Headers Size = 10

Everything is Ok

Size:       51200
Compressed: 13097
```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
1hBbYU]eQx
_eBX /(l~
;!AoiZK;}
]Y<I3J+:
GEm%C!{;
```
