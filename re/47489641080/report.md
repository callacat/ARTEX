# reverse-box run 47489641080

- 样本: http://119.3.40.126/router_plugin_new/acc-bundle-arm64.tar.gz
- sha256: d067e113303e18110d8c65735870b2b8ff4dcf188c6aa1981012b420b3ea929c
- size: 4895704
- ops: 7z,file,strings,upx
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: gzip compressed data, from Unix\012- , original size modulo 2^32 12421120\012- data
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
1 file, 4895704 bytes (4781 KiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = gzip
Headers Size = 10

----------
Path = sample
Size = 12421120
Packed Size = 4895704
Modified = 
Host OS = Unix
CRC = F34F7700


7-Zip 26.00 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-02-12
 64-bit locale=C.UTF-8 Threads:4 OPEN_MAX:65536, ASM

Scanning the drive for archives:
1 file, 4895704 bytes (4781 KiB)

Extracting archive: sample.bin
--
Path = sample.bin
Type = gzip
Headers Size = 10

Everything is Ok

Size:       12421120
Compressed: 4895704
```

## upx
```
                       Ultimate Packer for eXecutables
                          Copyright (C) 1996 - 2024
UPX 4.2.4       Markus Oberhumer, Laszlo Molnar & John Reiser    May 9th 2024

        File size         Ratio      Format      Name
   --------------------   ------   -----------   -----------
upx: sample.bin: NotPackedException: not packed by UPX
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
(无命中)
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
',\=#2Os
1wekDN\[1
}]_OWuwx
0__;]To<
qxNr:E_^
uq=2D9G8ZU
)z}!A[E'
`m^Z"sB{
Q`4_`\Wt
55K@6jjzA6jj
kbv3@6jj
YWRcewl[Y
'k4,6i4,6i4,6q
yCUTf(oh
>~-phn.9
`|wc|Wb|W`|s
1'r.@Gr.@G
=oQStzF{
vv[dTK(<
|<#&?X0^
CCnEQOE{{
N|z{~U4E
%GSW~>9z
Gzvir/+Q
<Nd;D`Wk
XQ|,VL9p8?
?[GqCG!M
YgRNFlPt
qvL3BNw]
gykul7}I
8u|ic9J,-
1K:0O;1O
w^DKn"`p
?5z=;!On=
m+[D84+TV
>?4 7I[h1F
RoM#^K]3-?
<uyWx%uU
xV8lwd!;x
_9B_D<r_
```
