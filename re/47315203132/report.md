# reverse-box run 47315203132

- 样本: https://web.archive.org/web/20240303171207/https://update.leigod.com/soft/leigod/osx/1.0.0.0/LeiGodSetup_1.0.3_arm64.dmg
- sha256: a47b061ee9639d250f5bd2d9c2babbd5ffc09df6a627b3e4dc17ba4b85da00de
- size: 106225298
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
1 file, 106225298 bytes (102 MiB)

Listing archive: sample.bin

--
Path = sample.bin
Type = Dmg
Physical Size = 106225298
Method = Copy Zero2 ZLIB CRC
Blocks = 270
Cluster Size = 1048576
Comment = 
{
unpack-size: 299702272
ID: 1c82d236e509401f99b083eeffacd413
master-checksum: CRC: C8174013
pack-checksum: CRC: 9AA5D1FB
pack-offset: 0
pack-length: 105542412
xml-offset: 105542412
xml-length: 682374
}
----
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Size = 299663360
Packed Size = 105542007
Comment = disk imageÔºàApple_HFSÔºö4Ôºâ
Method = Copy Zero2 ZLIB CRC
Blocks = 263
Cluster Size = 1048576
Checksum = 0400CCDE
ID = 4
--
Path = 4.disk imageÔºàApple_HFSÔºö4Ôºâ
Type = HFS
Physical Size = 299663360
Method = HFS+
Cluster Size = 4096
Free Space = 30416896
Created = 2023-11-21 09:23:02
Modified = 2023-11-21 01:23:05

----------
Path = 雷神加速器
Folder = +
Size = 
Packed Size = 
Created = 2023-11-21 01:23:02
Modified = 2023-11-21 01:23:05
Accessed = 2023-11-21 01:23:05
Metadata Changed = 2023-11-21 01:23:05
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
uQsmm%2>
yW':8&2.:08
#:?7v~rv~
EH?H'I=%
;H?H'I=%k$ulN
^tmOP|;W
0f43vYKY
HE*)iSi_PB
C@@@@@@@@@@@@@
bpU(b&hw
/UO<cQY!9
SN6zPc&L
fXEPMMH7
Il*i"M6%
!                                                
           
ksXf?'?xC
<88,ITzyk
/B<%B,pw(
`Sc$'UI"
?1:BFR}W
!q)gXAwy/
6D>\O;{6
Q,|E:]b 
:xHvob~gE
>3 5V)vQP@s
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
%lH=+uDQ;a*
Lo|2b|Oc
"l[s'$iW
;7(3`q/p
)*Hh.Dd%i-
+w,`pRnZ
*0lmEM4Xt
Mtq].l&2
B6_;"^\U
```
