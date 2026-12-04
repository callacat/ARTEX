# reverse-box run 47369134895

- 样本: http://119.3.40.126/router_plugin/acc-gw.linux.amd64
- sha256: c26e2cde79ef21991834a94232520d1e5ac2df88a6382cb436a61865a8d9c15e
- size: 5037080
- ops: file,strings,upx,7z
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: ELF 64-bit LSB executable, x86-64, version 1\012-  (SYSV), statically linked, no section header\012- data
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
1 file, 5037080 bytes (4920 KiB)

Listing archive: sample.bin


ERROR: sample.bin : Cannot open the file as archive



Errors: 1

7-Zip 26.00 (x64) : Copyright (c) 1999-2026 Igor Pavlov : 2026-02-12
 64-bit locale=C.UTF-8 Threads:4 OPEN_MAX:65536, ASM

Scanning the drive for archives:
1 file, 5037080 bytes (4920 KiB)

Extracting archive: sample.bin
ERROR: sample.bin
Cannot open the file as archive


Can't open as archive: 1
Files: 0
Size:       0
Compressed: 0
```

## upx
```
                       Ultimate Packer for eXecutables
                          Copyright (C) 1996 - 2024
UPX 4.2.4       Markus Oberhumer, Laszlo Molnar & John Reiser    May 9th 2024

        File size         Ratio      Format      Name
   --------------------   ------   -----------   -----------
  13155496 ->   5037080   38.29%   linux/amd64   sample.bin
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
$Info: This file is packed with the UPX executable packer http://upx.sf.net $
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
8SMAP33BbQ14P2xyG4Cs/VlRYoNiex4KYmLc27Nv7/ytDWvfCF6g8JTOa2qqe4/tFnhTuNemMrCQU4VKiZd
debugCal
 error:#
8Z,<ZLi'
dtl:>vl@
mha@H]^p}DC
tH.v~&.A
PPPPP0BV
1q=HGN>`
!Q#FEM]=
uko%e@h!
aM)9pCo 9
sWO:Yk U
y-IFm$oD)a0
lzC _"^!
O)tE)!i~XW
2?1luH*'
Sa?0* ay
l)&)e`Q`
@YLjfCmh
<dbM"WA@
zVu+^@Mh
?6B2rjcCStj
8Uf<.*j5
GODEBUG=
D*huwHU4
j?cul{a<
Ds\$@FF*
6 X3 X~w?a
%bQdOHQk
memprofihJ
!uvA(sSB
e>{@1%i\"y
Z'`lT&M%FC
`-,<z(|z`
5hWIATb.
?\v|Hiul
X-Wa- 3,;
J$Z_D(sCRV
IJ}8|vy6
```
