# reverse-box run 47315820157

- 样本: https://web.archive.org/web/20240303171207/https://update.leigod.com/soft/leigod/osx/1.0.0.0/LeiGodSetup_1.1.4_x64.dmg
- sha256: a5143ade681624f93e9d22341cb4c955bb064a80150793f4498d1d14b53f9093
- size: 117811390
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
1 file, 117811390 bytes (113 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = Dmg
Physical Size = 117811390
Method = Copy Zero2 ZLIB CRC
Blocks = 292
Cluster Size = 1048576
Comment = 
{
unpack-size: 325136384
ID: 0437c36a513b4bdd8e9066cabc39bcb9
master-checksum: CRC: 64650D14
pack-checksum: CRC: F3055FF0
pack-offset: 0
pack-length: 117311393
xml-offset: 117311393
xml-length: 499485
}
----
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Size = 325095424
Packed Size = 117310986
Comment = disk imageÔºàApple_HFSÔºö4Ôºâ
Method = Copy Zero2 ZLIB CRC
Blocks = 285
Cluster Size = 1048576
Checksum = 15A120A0
ID = 4
--
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Type = HFS
Physical Size = 325095424
Method = HFS+
Cluster Size = 4096
Free Space = 32731136
Created = 2025-07-16 15:38:05
Modified = 2025-07-16 07:38:08

----------
Path = 雷神加速器
Folder = +
Size = 
Packed Size = 
Created = 2025-07-16 07:38:05
Modified = 2025-07-16 07:38:08
Accessed = 2025-07-16 07:38:08
Metadata Changed = 2025-07-16 07:38:08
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
WU>!.462(*$
Ud~Fs5I=m
_zE:^ZSr[2C
O|I<V\]tS4M
af~em4?s
]tm7koyT
QGq97Kog
%fy_j?s}
mC~j;5RV
&]%Yi3N3f
;szY@plf3A
1W:?kdl(
1Mdc^Xux.
Lo|2b|Oc
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
Mtq].l&2
0m^}oCMX
T|%8yex(
/M&aLj<%
Lo|2b|Oc
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
i1g=P[ON
Aqn-R5cn
a|I()tuE`no
O:=yY6~|
`U6VM,pKz
`^ep{+T5
6Nd87]j0
#}o-(U7k
}w;X-6n0
I\P}on~v~o
50ozSIAM
```
