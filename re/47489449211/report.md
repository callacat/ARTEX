# reverse-box run 47489449211

- 样本: http://119.3.40.126/router_plugin_new/acc-bundle-arm64.tar.gz
- sha256: d067e113303e18110d8c65735870b2b8ff4dcf188c6aa1981012b420b3ea929c
- size: 4895704
- ops: binwalk,file,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: gzip compressed data, from Unix\012- , original size modulo 2^32 12421120\012- data
```

## binwalk 扫描（前 60 行）
```

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             gzip compressed data, from Unix, last modified: 1970-01-01 00:00:00 (null date)


Extractor Exception: In order to execute third party applications as root, binwalk must be run with root privileges.
----------------------------------------------------------------------------------------------------
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/binwalk/core/module.py", line 258, in __init__
    self.load()
    ~~~~~~~~~^^
  File "/usr/lib/python3/dist-packages/binwalk/modules/extractor.py", line 166, in load
    raise ModuleException("In order to execute third party applications as %s, binwalk must be run with root privileges." % self.runas_user)
binwalk.core.exceptions.ModuleException: In order to execute third party applications as root, binwalk must be run with root privileges.
----------------------------------------------------------------------------------------------------

```

## 7z 列表（前 60 行）
```
(未跑 7z)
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
