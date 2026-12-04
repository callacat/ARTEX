# reverse-box run 47315519016

- 样本: https://web.archive.org/web/20240303171207/https://update.leigod.com/soft/leigod/osx/1.0.0.0/LeiGodSetup_1.1.4_arm64.dmg
- sha256: a8acf2522d2f997aa02bbe8c6cc473cfd2044e6c3ea63d12c4ba0522cd85c4e4
- size: 112201534
- ops: file,7z,strings
- note: ARTEX 请求（网关代投）

## 文件类型
```
sample.bin: zlib compressed data\012- data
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
1 file, 112201534 bytes (108 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = Dmg
Physical Size = 112201534
Method = Copy Zero2 ZLIB CRC
Blocks = 286
Cluster Size = 1048576
Comment = 
{
unpack-size: 318040064
ID: 54cf80da9c0049a5a803e4c4a220f96b
master-checksum: CRC: 325E9386
pack-checksum: CRC: CB9296D3
pack-offset: 0
pack-length: 111701892
xml-offset: 111701892
xml-length: 499130
}
----
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Size = 318001152
Packed Size = 111701487
Comment = disk imageÔºàApple_HFSÔºö4Ôºâ
Method = Copy Zero2 ZLIB CRC
Blocks = 279
Cluster Size = 1048576
Checksum = 541D9464
ID = 4
--
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Type = HFS
Physical Size = 318001152
Method = HFS+
Cluster Size = 4096
Free Space = 32083968
Created = 2025-07-16 15:54:51
Modified = 2025-07-16 07:54:54

----------
Path = 雷神加速器
Folder = +
Size = 
Packed Size = 
Created = 2025-07-16 07:54:51
Modified = 2025-07-16 07:54:54
Accessed = 2025-07-16 07:54:54
Metadata Changed = 2025-07-16 07:54:54
Mode = drwxr-xr-x
Alternate Stream = -
Method = 

```

## upx
```
(未跑 upx)
```

## 字符串命中（URL / 路径 / 版本 / 关键词）
```
" id="W5M0MpCehiHzreSzNTczkc9d"?> <x:xmpmeta xmlns:x="adobe:ns:meta/" x:xmptk="Adobe XMP Core 6.0-c002 79.164488, 2020/07/10-22:06:53        "> <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"> <rdf:Description rdf:about="" xmlns:xmp="http://ns.adobe.com/xap/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:photoshop="http://ns.adobe.com/photoshop/1.0/" xmlns:xmpMM="http://ns.adobe.com/xap/1.0/mm/" xmlns:stEvt="http://ns.adobe.com/xap/1.0/sType/ResourceEvent#" xmp:CreatorTool="Adobe Photoshop 22.0 (Macintosh)" xmp:CreateDate="2023-04-19T17:18:06+08:00" xmp:ModifyDate="2023-06-06T11:15:49+08:00" xmp:MetadataDate="2023-06-06T11:15:49+08:00" dc:format="image/png" photoshop:ColorMode="3" photoshop:ICCProfile="sRGB IEC61966-2.1" xmpMM:InstanceID="xmp.iid:27649151-2cee-4675-a853-091a7e104cc7" xmpMM:DocumentID="xmp.did:27649151-2cee-4675-a853-091a7e104cc7" xmpMM:OriginalDocumentID="xmp.did:27649151-2cee-4675-a853-091a7e104cc7"> <xmpMM:History> <rdf:Seq> <rdf:li stEvt:action="created" stEvt:instanceID="xmp.iid:27649151-2cee-4675-a853-091a7e104cc7" stEvt:when="2023-04-19T17:18:06+08:00" stEvt:softwareAgent="Adobe Photoshop 22.0 (Macintosh)"/> </rdf:Seq> </xmpMM:History> </rdf:Description> </rdf:RDF> </x:xmpmeta> <?xpacket end="r"?>
" id="W5M0MpCehiHzreSzNTczkc9d"?> <x:xmpmeta xmlns:x="adobe:ns:meta/" x:xmptk="Adobe XMP Core 6.0-c002 79.164352, 2020/01/30-15:50:38        "> <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"> <rdf:Description rdf:about="" xmlns:xmp="http://ns.adobe.com/xap/1.0/" xmlns:xmpMM="http://ns.adobe.com/xap/1.0/mm/" xmlns:stRef="http://ns.adobe.com/xap/1.0/sType/ResourceRef#" xmp:CreatorTool="Adobe Photoshop 21.1 (Macintosh)" xmpMM:InstanceID="xmp.iid:5F026BF9CA8811ECB36281179983366B" xmpMM:DocumentID="xmp.did:5F026BFACA8811ECB36281179983366B"> <xmpMM:DerivedFrom stRef:instanceID="xmp.iid:5F026BF7CA8811ECB36281179983366B" stRef:documentID="xmp.did:5F026BF8CA8811ECB36281179983366B"/> </rdf:Description> </rdf:RDF> </x:xmpmeta> <?xpacket end="r"?>
```

## 原始字符串（前 40 行，完整见 out/strings.txt）
```
S)*:>86|pX
tMsJ3LSQ=
}`G!AOSO
:?on~*n~AL
"#KiYO[Z
F$*G?zH<
           
6*,<446*
-GTS6][Q
4Du|Iqr?g+..eb
tt0Vt5}O<
+*M*b&wp
Y;@&-gis
/Jj?#_VV
Y<.>X?xV
f8]5_}xn
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
rHB~Lb=H
Lo|2b|Oc
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
Mtq].l&2
6siJYW&X
50ozSIAM
XQ/ba$yY
dsyV1QjX
=f:Zv?*w
M:InHvZnC>e
>]3EU),f;
43\8e^I}8
+$7];GK$
n?.h@n4^
qBkN$vbQ
```
