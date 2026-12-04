# reverse-box run 47238638014

- 样本: https://update.leigod.com/soft/channel/LeiGodSetup_guanwang_hd2.exe
- sha256: 8416a56e19c9b06d0160b1a299924b1d2f805e89d499413a05319d1a7f89bbce
- size: 148182840
- ops: file,7z,strings
- note: CMP-590 回归：原任务在 oraarm 本地跑炸盘的那类样本，改由 runner 摊开

## 文件类型
```
sample.bin: PE32 executable for MS Windows 6.00 (GUI), Intel i386\012- , 8 sections\012- data
```

## binwalk 扫描（前 60 行）
```
(未跑 binwalk)
```

## upx
```
(未跑 upx)
```

## 关键字符串（前 80 行，完整见 out/strings.txt 前 3000 条）
```
!This program cannot be run in DOS mode.
.qtmetadr
P.qtmimed
P.fptable
D$X;D$,s=
uQ9D$<uF
#L$4+L$,
l$ ;l$,f
#L$4+L$,
\$(#l$4+l$,)\$
;l$Ts-;|$xs'
?		h@?		
?		h@?		
?		h@?		
T$<+T$4B
D$T+D$L@
D$X+D$P@
L$<+L$4A
L$@WUSj,
L$HVSj.Q
Lt$L;D$P
T$(;T$(|+
										
D$D_^][3
L$D_^][3
+T$\+t$X
D$HB+D$@WVQR@P
L$4SUVWP
D$,SUVWP
D$8;D$0t
D$d+E`+D$\
L$4@+L$l
L$t+L$lAj
D$\+D$T@
L$|+L$tA
D$ +X0+X(
\$LUVWQj
L$0@+T$ 
T$l+D$`+T$d;
D$4j"hh;
T$l9D$Pu
+T$L+|$Hf
L$\_^][3
t^9t$ptX
D$Dj'htD
D$H+D$@u
t$h+L$D+D$@
D$08G+t-
L$08O%t6
D$`8C(tZ
D$08C)tC
T$H+t$<+T$@
D$8j*h|Q
L$D+\$,+L$<C
+t$8+|$<
L$(SUVWP
NSVh4B		
D$@j)h$Z
D$<j'hlZ
D$0j,hP^
D$$j%h\d
D$,j%h\d
D$ j	h c
L$T_^][3
D$4j!hHx
L$TC;\$(|
#D$ #\$$
D8h+D9`i
\$lUVWjP
;D$$tIC;\$
D$H;(| h
QhnamePW
D$ PhOS/2
=ttcft<=
+t$l9t$ht
SVWh2/SO
+D$4+\$8UPSW
Pj,hheadV
zHstibuu
L$|_^][3
```
