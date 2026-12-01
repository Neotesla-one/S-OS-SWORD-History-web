# S-OS "SWORD" X1/X1turbo版　ソースリスト・ダンプリスト読み取りと検証

- 出典：『Oh!MZ』1986年2月号「THE SENTINEL 全機種共通システム 第13回 ディスク対応S-OS"SWORD"」
- 対象
  - リスト2-A「X1/X1turboメイン部（参考）」ソースリスト（誌面52〜56ページ）
  - リスト1-A「X1/X1turboメイン部」ダンプリスト（誌面46〜47ページ）
  - リスト1-D「全機種共通DOSモジュール」ダンプリスト（誌面50〜51ページ）
  - リスト1-E「X1/X1turboディスクI/O」ダンプリスト（誌面51ページ）
- 作成：2026-11-19

## 1. 作業方法

1. PDFの該当ページを400dpiで画像化した。
2. ダンプリスト：行を切り出して文字ごとに認識し、各行の行チェックサム、16行ごとのSUM行（桁ごとの縦合計）、SUM行末尾の総合計の3種類で照合した。照合が合わない箇所は画像を目視して確定した。
3. ソースリスト：誌面画像を約30行ずつに分けて全範囲を目視で読み、添付の参考OCRテキストと1行ずつ突き合わせて修正した。
4. 読み取ったソースを構造化構文（`IF … THEN …` など）から通常のZ80ニーモニックに変換し、アセンブラ（pasmo）でアセンブルした。その結果を、誌面ソースのアドレス・機械語欄とリスト1-Aのダンプと1バイト単位で比較した。
5. 確定したソースとダンプをもとに、コードの合理性を検査した。

## 2. 検証結果のまとめ

### 2.1 ダンプリストのチェックサム

| リスト                      | 範囲                            | データ行 | 行チェックサム | SUM行（縦合計）    | SUM行の総合計 |
| --------------------------- | ------------------------------- | -------- | -------------- | ------------------ | ------------- |
| 1-A X1/X1turboメイン部      | 1500–1C7F, 1F00–207F, 2900–297F | 304行    | 全行一致       | 19ブロック全桁一致 | 全一致        |
| 1-D 全機種共通DOSモジュール | 2100–28FF, 2A00–2AFF            | 288行    | 全行一致       | 18ブロック全桁一致 | 全一致        |
| 1-E X1/X1turboディスクI/O   | 2B00–2CFF                       | 64行     | 全行一致       | 4ブロック全桁一致  | 全一致        |

- 誌面のダンプには、チェックサムの不一致（誤植）は見つからなかった。
- リスト1-Aは1C80〜1EFFを掲載していない（ソース上は1C82以降が未使用領域）。
- リスト1-Dは2900〜29FFを掲載していない（その範囲は機種別メイン部の内部ジャンプテーブル・ワーク）。

### 2.2 ソースとダンプの照合

- 読み取ったソースをアセンブルした結果は、リスト1-Aの全範囲（1500–1C7F、1F00–207F、2900–297F）と**1バイトも違わなかった**。
- 誌面ソースのアドレス欄・機械語欄の目視読み取りとも一致した。
- 誌面にはソース786行目の印字がない（アドレスは1B92→1B94と2バイト進む）。ダンプの1B92–1B93は `3E 01` なので、`LD A,1` と復元した。
- ソースの外部参照（DOSモジュールのエントリ19か所）は、どれもダンプ上で直前がRET（C9）などの区切りになっており、ルーチン先頭として妥当である。
- DOSモジュール・ディスクI/Oのダンプから、X1メイン部の公開ジャンプテーブル（1F8E–2038）と内部テーブル（2900–)を指すCALL/JP/LD命令を拾い出した。74か所すべてが正しいエントリ境界・ワークアドレスを指していた。

### 2.3 参考OCRテキストとの相違（誌面画像とアセンブル結果で確認済み）

| 行                 | 参考OCR                       | 誌面（本書の読み）            | 根拠・影響                                                   |
| ------------------ | ----------------------------- | ----------------------------- | ------------------------------------------------------------ |
| 57                 | `XHOT EQU $2100`              | `%HOT EQU $2100`              | 誌面画像                                                     |
| 1000               | `#HOT JP XHOT`                | `#HOT JP %HOT`                | 誌面画像                                                     |
| 335–338            | `RLCA` ×4                     | `RRCA` ×4                     | 機械語欄・ダンプとも `0F`。4回回転なので結果は同じだが、バイト値は異なる |
| 745, 748           | `IF A="*" THEN …`             | `IF A="." THEN …`             | 機械語欄・ダンプとも `FE 2E`                                 |
| 942                | `#FATBF DW $2B00`             | `#FATBF DW $2E00`             | 機械語欄 `00 2E`、ダンプ1F62–1F63 = `00 2E`                  |
| 1046               | `LD HL,(#SIZE):LD (@SIZE),HL` | `LD HL,(@SIZE):LD (#SIZE),HL` | 機械語欄・ダンプとも `2A 92 14 22 72 1F`                     |
| 845                | 命令欄に `OUT`                | ラベル `OUT`                  | 誌面画像（#OUTの飛び先）                                     |
| 786                | `LD A,1`（注記なし）          | 誌面に印字なし                | 参考OCRの冒頭注記は「786行は欠番」としているが、本文にはこの行が入っている |
| 56, 58             | `;`                           | 空行                          | 誌面画像                                                     |
| 362, 371, 379, 394 | `; ****`                      | `;      *****`                | コメントのみ                                                 |
| 534                | `;$A`                         | `;$A0`                        | コメントのみ                                                 |

- 参考OCRの注記「リスト1-Aの対応する1F63Hの値は2Fである」は誤りである。ダンプは `1F60 10 00 00 2E 00 2F 50 00 :BD` で、1F63は `2E`、1F65が `2F`（#DTBUFの上位バイト）。この値はソースの `$2E00` と一致しており、**ソースとダンプの間に食い違いはない**。

## 3. コードの合理性チェック（X1/X1turboメイン部）

### 3.1 不具合と判断したもの

**(1) `#PEEK@` / `#POKE@` がブロック転送ルーチンを呼んでいない（965・967行）** `#PEEK@ JP PEEK`（1F91: `C3 C3 17`）と `#POKE@ JP POKE`（1F97: `C3 B6 17`）は、どちらも1バイト版の `PEEK` / `POKE` に飛ぶ。ブロック転送用の `POKE@`（17CF）と `PEEK@`（17E3）は、ダンプ全体を探してもどこからも参照されていない死にコード（各ルーチン末尾の `DS 2` を含めて40バイト）である。 `#PEEK@` / `#POKE@` をブロック転送として呼ぶと、HL+$4000番地のI/Oに対してAを1バイト入出力するだけで、BC・DEの指定は無視される。意図どおりなら次の修正になる。

- 1F91: `C3 E3 17`（JP PEEK@）
- 1F97: `C3 CF 17`（JP POKE@）

**(2) `#FILE` がデバイス名エラーを返さない（584〜594行）** `FNAME` は、`%DEVCHK` がエラー（Cy=1）を返すと601行の `RET C` で抜ける。ところが `FILE` はその戻り値を確かめずに `NAMEBF` を `@IBUF` へ18バイト転送し、最後の `OR A` でCyを0にして戻る。このため、誤ったデバイス名を与えても呼び出し側には成功として伝わる。さらに、このとき転送されるファイル名は、先頭の属性バイト以外が前回の残りである。 修正案：585行の `CALL FNAME` の直後に `RET C` を入れる。

### 3.2 要確認（意図による可能性があるもの）

**(3) `FSAME` で `%FTYPE` とファイル属性がドライブ名で上書きされる（690〜696行）** `FSAME` は `LD A,(#DSK)` の直後に `CALL FNAME` している。`FNAME` は入口のAを属性として `NAMEBF+0` と `%FTYPE` に書き込むので、比較のたびに `%FTYPE` がドライブ名の文字コード（例：`'A'`=41H）になる。比較は `TCOMP`（+1から）で行うため照合自体には影響しないが、`%FTYPE` を後で参照する処理には副作用が残る。`FNAME` のエラー（Cy）を見ていない点は(2)と同じである。

**(4) 装置 `Q` のエラー処理が他の経路と違う（907〜915行）** `TPACH` は `#DSK='Q'` のとき `POP HL` を2回実行し、`WRI/TWRD/RDI/TRDD` の呼び出し元へ直接戻る。そのため `SETER` のエラーコード変換（`ERTBL`）を通らず、生の値2がそのまま返る（変換表を通せば1になる値）。HLも書き換わる。 `TDIR` 経由では、戻ったCy=1・A=2が `TDER` の `OR A` で消され、エラーにならずに正常終了する。

**(5) `SETER` にエラー番号の範囲チェックがない（892〜905行）** ROM側がCy=1・A=0で戻ると、`DEC A` で255になり、`ERTBL` の手前1バイト（1C48 = `C9`）を読んで $C9 を返す。番号が6以上でも表の外を読む。ROMが返す値が1〜5に限られるなら実害はない。

**(6) `PRINT` の桁カウンタ（108〜124行）** `XMCNV` で $00 に変換された制御コード（ESC、BSなど）や、$0C（画面消去）も `@PRCNT` を1増やす。このため、制御コードを出力したあとの `TAB` の位置がずれる。`@PRCNT` がリセットされるのは $0D（改行）のときだけである。

### 3.3 冗長な箇所

- **`LPRNT` の改行変換が二重になっている（173行と200〜203行）**。173行で $0D を $0A に変換済みのEを使うため、201行の `CP $0D` は常に不成立になる。200〜203行（6バイト）は実行上意味がない。
- `TROPN2` は属性を `AND $07` で比較する（731行）が、`FSAME` は `AND $87` で比較する（682・686行）。マスクがそろっていない。

### 3.4 確認して問題なしと判断した主な点

- 構造化構文の展開はすべて意図どおりの機械語になっている。`IF A<>0 JR` → `OR A / JR NZ`、`IF cond THEN …` → 逆条件のJRで飛び越し、`IF DEC(DE)<>0 JR` → `DEC DE / LD A,D / OR E / JR NZ`、`RCF` → `OR A`。
- テープ入出力（`WRISB` など）は、`MOTOFF` がAFを保存し、`X1` のパッチ復帰処理はフラグを変えない。そのため、ROMが返したエラーのCyは最後まで保たれる。`MZ2400` と `X1` の書き換え先10か所は、値の対応も含めて対称になっている。
- `BOOT`（832〜836行）は、FFFEHに `OUT ($00),A`（A=$1D、ポート1D00H）を置いて実行し、PCが0000Hへ回り込むことでIPLへ戻る。X1の定石どおりの手順である。
- `MPRNT` は文字列が0で終わり、`COLD` のメッセージは `DW $000D`（0D 00）で正しく終わっている。
- `PCOLD` の `LDIR`（$18バイト）は、`SCRLDAT` の16バイトと `DS 8` の合計24バイトに一致する。
- `LOCHK` の範囲判定（X≦@WIDTH−1、Y≦#MXLIN−1）と、エラー時のCy・A=14は整合している。
- 公開ジャンプテーブル（1F8E〜2038）は3バイト間隔で抜けがない。最後の `JP BOOT` の上位バイトが2038の `1B` で、ダンプと一致する。

## 4. ソースリスト（リスト2-A　X1/X1turboメイン部）

- 列の並びは誌面と同じく「アドレス／機械語／行番号／ラベル・命令」。機械語は誌面と同じく1行7バイトで折り返した。
- アドレスと機械語は、読み取ったソースをアセンブルした値である。誌面の機械語欄とリスト1-Aのダンプの両方と一致することを確認した。
- 字下げ（構造化のネスト）は誌面上の位置から推定した。ニーモニックとオペランドの間の空白は正規化してある。

```
0000                         1 ;************************
0000                         2 ; S-OS (HuBASIC MON)
0000                         3 ; X1/C/D/F/turbo
0000                         4 ;************************
0000                         5         OFFSET $A000-$1500
1500                         6         ORG $1500
1500                         7
1500                         8 IOSCRL  EQU $066A
1500                         9 @GETL   EQU $0003
1500                        10 @PRINT  EQU $0013
1500                        11 @INKEY  EQU $001B
1500                        12 @BRKEY  EQU $004A
1500                        13 @INT    EQU $0054
1500                        14 @ADRC2  EQU $054D
1500                        15 @BELL   EQU $07F7
1500                        16 @CMT    EQU $0DEC
1500                        17 @WRI    EQU $003B
1500                        18 @WRD    EQU $003E
1500                        19 @RDI    EQU $0041
1500                        20 @RDD    EQU $0044
1500                        21 @WIDTH  EQU $0007
1500                        22 @DSPXY  EQU $000E
1500                        23 @KBUF   EQU $FF00
1500                        24 @IBUF   EQU $1480
1500                        25 @NAME   EQU $1481
1500                        26 @SIZE   EQU $1492
1500                        27 @DTADR  EQU $1494
1500                        28 @EXADR  EQU $1496
1500                        29 @STACK  EQU $0000
1500                        30 @MON    EQU $1000
1500                        31 @WIDCH  EQU $004D
1500                        32 @CLKSW  EQU $0E90
1500                        33 @KBFSW  EQU $0EA5
1500                        34 @REPSW  EQU $0366
1500                        35 @MEMAX  EQU $FF00
1500                        36         ;
1500                        37 WOPEN   EQU $22B3
1500                        38 ROPEN   EQU $22FA
1500                        39 WRD     EQU $232D
1500                        40 RDD     EQU $234F
1500                        41 GETFCB  EQU $237C
1500                        42 DIR     EQU $2419
1500                        43 KILL    EQU $2477
1500                        44 NAME    EQU $24AC
1500                        45 SET     EQU $2508
1500                        46 RESET   EQU $2526
1500                        47 DSKRED  EQU $2544
1500                        48 DSKWRT  EQU $255A
1500                        49 RDVSW   EQU $25AD
1500                        50 SDVSW   EQU $25C9
1500                        51         ;
1500                        52 P#FNAM  EQU $27E3
1500                        53 DEVCHK  EQU $2851
1500                        54 TPCHK   EQU $2863
1500                        55 ERROR   EQU $286C
1500                        56
1500                        57 %HOT    EQU $2100
1500                        58
1500                        59 ;------------------------
1500                        60 COLD
1500 CD F5 1B               61         CALL PCOLD
1503 22 2B 01               62         LD   ($012B),HL
1506 3E 50                  63         LD   A,80
1508 CD 4D 00               64         CALL @WIDCH
150B 01 00 10               65         LD   BC,$1000
150E AF                     66         XOR  A
150F ED 79                  67         OUT  (C),A
1511 04                     68         INC  B
1512 ED 79                  69         OUT  (C),A
1514 04                     70         INC  B
1515 ED 79                  71         OUT  (C),A
1517 32 90 0E               72         LD   (@CLKSW),A
151A 32 7C 1F               73         LD   (#LPSW),A
151D 32 7D 1F               74         LD   (#DVSW),A
1520 32 50 15               75         LD   (@PRCNT),A
1523 3C                     76         INC  A
1524 32 A5 0E               77         LD   (@KBFSW),A
1527 32 66 03               78         LD   (@REPSW),A
152A CD E2 1F               79         CALL #MPRNT
152D 0C                     80         DB $0C
152E 3C 3C 3C 3C 3C 20 53   81         DM "<<<<< S-OS  SWORD >>>>> "
1535 2D 4F 53 20 20 53 57
153C 4F 52 44 20 3E 3E 3E
1543 3E 3E 20
1546 0D 00                  82         DW $000D
1548 2A 7E 1F               83         LD   HL,(#USR)
154B E9                     84         JP   (HL)
154B E9                     85
154C                        86 VER
154C 21 20 20               87         LD HL,$2020 ;X1 VER2.0 ****
154F C9                     88         RET
154F C9                     89
1550                        90 @PRCNT
1550 00                     91         DB 0
1551                        92 ;------------------------
1551                        93 PRNTS
1551 F5                     94         PUSH AF
1552 3E 20                  95          LD A," "
1554 18 0F                  96          JR   PRINT+1
1556                        97 LTNL
1556 F5                     98         PUSH AF
1557 3E 0D                  99          LD   A,$0D
1559 18 0A                 100          JR   PRINT+1
155B                       101 NL
155B F5                    102         PUSH AF
155C 3A 50 15              103          LD   A,(@PRCNT)
155F B7 20 F5              104          IF A<>0 JR LTNL+1
1562 F1                    105         POP  AF
1563 C9                    106         RET
1563 C9                    107
1564                       108 PRINT
1564 F5                    109         PUSH AF
1565 CD 04 18              110         CALL XMCNV
1568 F5                    111         PUSH AF
1569 FE 0D                 112         CP   $0D
156B 3A 50 15              113           LD   A,(@PRCNT)
156E 20 02 3E FF           114           IF Z THEN LD A,$FF
1572 3C                    115           INC  A
1573 32 50 15              116           LD   (@PRCNT),A
1576 3A 7C 1F              117           LD   A,(#LPSW)
1579 B7 28 05 F1 F5 CD BF  118           IF A<>0 THEN POP AF PUSH AF CALL LPRNT
1580 15
1581 F1                    119          POP  AF
1582 F5                    120          PUSH AF
1583 CD 13 00              121           CALL @PRINT
1586 F1                    122          POP  AF
1587 F1                    123         POP  AF
1588 C9                    124         RET
1588 C9                    125
1589                       126 MSG
1589 F5                    127         PUSH AF
158A D5                    128         PUSH DE
158B 1A                    129         LD   A,(DE)
158C FE 0D                 130         CP   $0D
158E 28 12                 131         JR   Z,MSX1
1590 CD 64 15              132         CALL PRINT
1593 13                    133         INC  DE
1594 18 F5                 134         JR   MSG+2
1594 18 F5                 135
1596                       136 MSX
1596 F5 D5                 137         PUSH AF PUSH DE
1598 1A                    138         LD   A,(DE)
1599 B7                    139         RCF
159A 28 06                 140         JR   Z,MSX1
159C CD 64 15              141         CALL PRINT
159F 13                    142         INC  DE
15A0 18 F6                 143         JR   MSX+2
15A2                       144 MSX1
15A2 D1                    145         POP  DE
15A3 F1                    146         POP  AF
15A4 C9                    147         RET
15A4 C9                    148
15A5                       149 MPRNT
15A5 E3                    150         EX   (SP),HL
15A6 7E                    151         LD   A,(HL)
15A7 23                    152         INC  HL
15A8 B7 20 02 E3 C9        153         IF A=0 THEN EX (SP),HL RET
15AD CD 64 15              154         CALL PRINT
15B0 18 F4                 155         JR   MPRNT+1
15B0 18 F4                 156
15B2                       157 TAB
15B2 3A 50 15              158         LD   A,(@PRCNT)
15B5 90                    159         SUB  B
15B6 3F                    160         CCF
15B7 D8                    161         RET  C
15B8                       162 TAB1
15B8 CD 51 15              163         CALL PRNTS
15BB 3C                    164         INC  A
15BC 20 FA                 165         JR   NZ,TAB1
15BE C9                    166         RET
15BF                       167 ;------------------------
15BF                       168 LPRNT
15BF E5                    169         PUSH HL
15C0 D5                    170         PUSH DE
15C1 C5                    171         PUSH BC
15C2 F5                    172         PUSH AF
15C3 FE 0D 20 02 3E 0A     173         IF A=$0D THEN LD A,$0A
15C9 5F                    174         LD   E,A
15CA 16 10                 175         LD   D,16
15CC 21 00 00              176         LD   HL,0
15CF 01 01 1A              177         LD   BC,$1A01
15D2                       178 LPRNT10
15D2 ED 78                 179         IN   A,(C)
15D4 E6 08                 180         AND  8
15D6 28 12                 181         JR   Z,LPRNT20
15D8 2B                    182         DEC  HL
15D9 7C                    183         LD   A,H
15DA B5                    184         OR   L
15DB 20 F5                 185         JR   NZ,LPRNT10
15DD 15                    186         DEC  D
15DE 20 F2                 187         JR   NZ,LPRNT10
15E0 AF                    188         XOR  A
15E1 32 7C 1F              189         LD   (#LPSW),A
15E4 F1                    190         POP  AF
15E5 37                    191         SCF
15E6                       192 LPRNT11
15E6 C1                    193         POP  BC
15E7 D1                    194         POP  DE
15E8 E1                    195         POP  HL
15E9 C9                    196         RET
15E9 C9                    197
15EA                       198 LPRNT20
15EA 0D                    199          DEC  C
15EB 7B                    200          LD   A,E
15EC FE 0D                 201          CP   $0D
15EE 20 02                 202          JR   NZ,LPRNT21
15F0 3E 0A                 203          LD   A,$0A
15F2                       204 LPRNT21
15F2 ED 79                 205          OUT  (C),A
15F4 0E 03                 206          LD   C,3
15F6                       207          ;
15F6 3E 0E                 208          LD   A,$0E
15F8 ED 79                 209          OUT  (C),A
15FA 3C                    210          INC A ;LD A,$0F
15FB ED 79                 211         OUT  (C),A
15FD F1                    212          POP  AF
15FE B7                    213         OR   A
15FF 18 E5                 214         JR   LPRNT11
15FF 18 E5                 215
1601                       216 LPTON
1601 F5                    217         PUSH AF
1602 3E 01                 218         LD   A,1
1604 32 7C 1F              219          LD   (#LPSW),A
1607 F1                    220         POP  AF
1608 C9                    221         RET
1608 C9                    222
1609                       223 LPTOF
1609 F5                    224         PUSH AF
160A AF                    225          XOR  A
160B 32 7C 1F              226          LD   (#LPSW),A
160E F1                    227         POP  AF
160F C9                    228         RET
1610                       229 ;------------------------
1610                       230 GETL
1610 CD 69 1C              231         CALL PGETL
1613 30 09                 232         JR   NC,GETL1
1615 EB                    233         EX   DE,HL
1616 36 1B                 234         LD   (HL),$1B
1618 23                    235         INC  HL
1619 36 00                 236         LD   (HL),$00
161B 2B                    237         DEC  HL
161C EB                    238         EX   DE,HL
161D C9                    239         RET
161E                       240 GETL1
161E D5                    241         PUSH DE
161F 1A                    242         LD   A,(DE)
1620 B7 20 02 D1 C9        243         IF A=0 THEN POP DE RET
1625 CD F7 17              244         CALL MXCNV
1628 12                    245         LD   (DE),A
1629 13                    246          INC  DE
162A 18 F3                 247         JR   GETL1+1
162A 18 F3                 248
162C                       249 GETKY
162C 3E 00                 250         LD   A,0
162E CD 1B 00              251         CALL @INKEY
1631 B7 C8                 252          IF A=0 RET
1633 FE 03 20 03 3E 1B C9  253          IF A=3 THEN LD A,$1B:RET
163A C3 F7 17              254         JP   MXCNV
163A C3 F7 17              255
163D                       256 INKEY
163D CD 2C 16              257         CALL GETKY
1640 B7 28 FA              258          IF A=0 JR INKEY
1643 C9                    259         RET
1643 C9                    260
1644                       261 PAUSE
1644 CD 4A 00              262         CALL @BRKEY
1647 28 0E                 263          IF Z JR PAUSE1
1649 CD 2C 16              264         CALL GETKY
164C FE 20 20 0E           265          IF A<>" " JR PAUSE2
1650 CD 60 1C              266         CALL PATCH
1653 FE 1B 20 07           267          IF A<>$1B JR PAUSE2
1657                       268 PAUSE1
1657 E3                    269          EX   (SP),HL
1658 7E                    270          LD   A,(HL)
1659 23                    271          INC  HL
165A 66                    272          LD   H,(HL)
165B 6F                    273         LD   L,A
165C E3                    274         EX   (SP),HL
165D C9                    275         RET
165E                       276 PAUSE2
165E E3                    277         EX   (SP),HL
165F 23                    278         INC  HL
1660 23                    279         INC  HL
1661 E3                    280         EX   (SP),HL
1662 C9                    281         RET
1662 C9                    282
1663                       283 BELL
1663 E5                    284         PUSH HL
1664 D5                    285         PUSH DE
1665 C5                    286         PUSH BC
1666 F5                    287         PUSH AF
1667 CD F7 07              288         CALL @BELL
166A F1                    289         POP  AF
166B C1                    290         POP  BC
166C D1                    291         POP  DE
166D E1                    292         POP  HL
166E C9                    293         RET
166F                       294 ;------------------------
166F                       295 PRTHL
166F 7C                    296         LD   A,H
1670 CD 74 16              297         CALL PRTHX
1673 7D                    298         LD   A,L
1674                       299 PRTHX
1674 F5                    300         PUSH AF
1675 0F                    301         RRCA
1676 0F                    302         RRCA
1677 0F                    303         RRCA
1678 0F                    304         RRCA
1679 CD 7D 16              305         CALL PRTHX1
167C F1                    306         POP  AF
167D                       307 PRTHX1
167D CD 83 16              308         CALL ASC
1680 C3 64 15              309         JP   PRINT
1680 C3 64 15              310
1683                       311 ASC
1683 E6 0F                 312         AND  $0F
1685 F6 30                 313         OR   $30
1687 FE 3A D8              314         IF A<$3A RET
168A C6 07                 315         ADD  A,7
168C C9                    316         RET
168C C9                    317
168D                       318 HEX
168D D6 30                 319         SUB  "0"
168F D8                    320         RET  C
1690 FE 0A 38 07           321         IF A<10 JR HEX1
1694 FE 11 D8              322         IF A<17 RET
1697 D6 07                 323         SUB  7
1699 FE 10                 324         CP   $10
169B                       325 HEX1
169B 3F                    326         CCF
169C C9                    327         RET
169C C9                    328
169D                       329 AHEX
169D C5                    330         PUSH BC
169E 1A                    331          LD   A,(DE)
169F 13                    332         INC  DE
16A0 CD 8D 16              333         CALL HEX
16A3 38 0D                 334         JR   C,AHEX1
16A5 0F                    335         RRCA
16A6 0F                    336         RRCA
16A7 0F                    337         RRCA
16A8 0F                    338         RRCA
16A9 4F                    339         LD   C,A
16AA 1A                    340         LD   A,(DE)
16AB 13                    341         INC  DE
16AC CD 8D 16              342         CALL HEX
16AF 38 01                 343         JR   C,AHEX1
16B1 B1                    344         OR   C
16B2                       345 AHEX1
16B2 C1                    346         POP  BC
16B3 C9                    347         RET
16B3 C9                    348
16B4                       349 HLHEX
16B4 CD 9D 16              350         CALL AHEX
16B7 67                    351         LD   H,A
16B8 D4 9D 16              352         IF NC CALL AHEX
16BB 6F                    353         LD   L,A
16BC C9                    354         RET
16BD                       355 ;------------------------
16BD                       356 WRISB
16BD 2A 72 1F 22 92 14     357         LD HL,(#SIZE):LD (@SIZE),HL
16C3 2A 6E 1F 22 96 14     358         LD HL,(#EXADR):LD (@EXADR),HL
16C9 2A 70 1F 22 94 14     359         LD HL,(#DTADR):LD (@DTADR),HL
16CF 21 80 14              360         LD   HL,@IBUF
16D2 01 20 00              361         LD   BC,$20
16D5 CD 4E 1C              362         CALL TPACH ;      *****
16D8 B7 20 06 01 80 00 CD  363         IF A=0 THEN LD BC,$80 CALL MZ2400
16DF 44 17
16E1 CD 3B 00              364         CALL @WRI
16E4 CD AE 17              365         CALL MOTOFF
16E7 C3 79 17              366         JP   X1
16E7 C3 79 17              367
16EA                       368 TWRDSB
16EA 2A 70 1F              369         LD   HL,(#DTADR)
16ED ED 4B 72 1F           370         LD   BC,(#SIZE)
16F1 CD 4E 1C              371         CALL TPACH ;      *****
16F4 B7 CC 44 17           372         IF A=0 CALL MZ2400
16F8 CD 3E 00              373         CALL @WRD
16FB CD AE 17              374         CALL MOTOFF
16FE 18 79                 375         JR   X1
16FE 18 79                 376
1700                       377 RDISB
1700 21 80 14              378         LD   HL,@IBUF
1703 CD 4E 1C              379         CALL TPACH ;      *****
1706 01 20 00              380         LD   BC,$20
1709 B7 20 06 01 80 00 CD  381         IF A=0 THEN LD BC,$80 CALL MZ2400
1710 44 17
1712 CD 41 00              382         CALL @RDI
1715 CD AE 17              383         CALL MOTOFF
1718 E5                    384         PUSH HL
1719 2A 92 14 22 72 1F     385          LD HL,(@SIZE):LD (#SIZE),HL
171F 2A 94 14 22 70 1F     386          LD HL,(@DTADR):LD (#DTADR),HL
1725 2A 96 14 22 6E 1F     387          LD HL,(@EXADR):LD (#EXADR),HL
172B E1                    388         POP  HL
172C 18 4B                 389         JR   X1
172C 18 4B                 390
172E                       391 TRDDSB
172E 2A 70 1F              392         LD   HL,(#DTADR)
1731 ED 4B 72 1F           393         LD   BC,(#SIZE)
1735 CD 4E 1C              394         CALL TPACH ;      *****
1738 B7 CC 44 17           395         IF A=0 CALL MZ2400
173C CD 44 00              396         CALL @RDD
173F CD AE 17              397         CALL MOTOFF
1742 18 35                 398         JR   X1
1742 18 35                 399
1744                       400 MZ2400
1744 E5                    401         PUSH HL
1745 21 94 0D 36 24        402          LD HL,$0D94 LD (HL),36
174A 21 9D 0D 36 1B        403         LD HL,$0D9D LD (HL),27
174F 21 AF 0D 36 4C        404          LD HL,$0DAF LD (HL),76
1754 21 B8 0D 36 43        405          LD HL,$0DB8 LD (HL),67
1759 21 C0 0D 36 34        406          LD HL,$0DC0 LD (HL),52
175E 21 F0 0C 36 8A        407          LD HL,$0CF0 LD (HL),$8A
1763 21 FB 0C 36 A5        408          LD HL,$0CFB LD (HL),$A5
1768 21 04 0D 36 8A        409          LD HL,$0D04 LD (HL),$8A
176D 21 3B 0D 36 28        410          LD HL,$0D3B LD (HL),$28
1772 21 4E 0D 36 20        411          LD HL,$0D4E LD (HL),$20
1777 E1                    412         POP  HL
1778 C9                    413         RET
1778 C9                    414
1779                       415 X1
1779 E5                    416         PUSH HL
177A 21 94 0D 36 20        417         LD HL,$0D94 LD (HL),$20
177F 21 9D 0D 36 18        418          LD HL,$0D9D LD (HL),$18
1784 21 AF 0D 36 44        419          LD HL,$0DAF LD (HL),$44
1789 21 B8 0D 36 3C        420         LD HL,$0DB8 LD (HL),$3C
178E 21 C0 0D 36 2E        421         LD HL,$0DC0 LD (HL),$2E
1793 21 F0 0C 36 A5        422         LD HL,$0CF0 LD (HL),$A5
1798 21 FB 0C 36 8A        423          LD HL,$0CFB LD (HL),$8A
179D 21 04 0D 36 A5        424          LD HL,$0D04 LD (HL),$A5
17A2 21 3B 0D 36 20        425          LD HL,$0D3B LD (HL),$20
17A7 21 4E 0D 36 28        426          LD HL,$0D4E LD (HL),$28
17AC E1                    427         POP  HL
17AD C9                    428         RET
17AD C9                    429
17AE                       430 MOTOFF
17AE F5                    431         PUSH AF
17AF 3E 01                 432         LD   A,1
17B1 CD EC 0D              433         CALL @CMT
17B4 F1                    434         POP  AF
17B5 C9                    435         RET
17B6                       436 ;------------------------
17B6                       437 POKE
17B6 E5                    438         PUSH HL
17B7 C5                    439         PUSH BC
17B8 01 00 40              440         LD   BC,$4000
17BB 09                    441         ADD  HL,BC
17BC 44 4D                 442         LD   BC,HL
17BE ED 79                 443         OUT  (C),A
17C0                       444 POKE1
17C0 C1                    445         POP  BC
17C1 E1                    446         POP  HL
17C2 C9                    447         RET
17C2 C9                    448
17C3                       449 PEEK
17C3 E5                    450         PUSH HL
17C4 C5                    451         PUSH BC
17C5 01 00 40              452         LD   BC,$4000
17C8 09                    453         ADD  HL,BC
17C9 44 4D                 454         LD   BC,HL
17CB ED 78                 455         IN   A,(C)
17CD 18 F1                 456         JR   POKE1
17CD 18 F1                 457
17CF                       458 POKE@
17CF C5                    459         PUSH BC
17D0 4B                    460         LD   C,E
17D1 3E 40                 461         LD   A,$40
17D3 82                    462         ADD  A,D
17D4 47                    463         LD   B,A
17D5 D1                    464         POP  DE
17D6                       465 POKE@1
17D6 7E 23                 466         LD A,(HL):INC HL
17D8 ED 79 03              467         OUT (C),A:INC BC
17DB 1B 7A B3 20 F6        468         IF DEC(DE)<>0 JR POKE@1
17E0 C9                    469         RET
17E1 00 00                 470         DS 2
17E1 00 00                 471
17E3                       472 PEEK@
17E3 C5                    473         PUSH BC
17E4 4B                    474         LD   C,E
17E5 3E 40                 475         LD   A,$40
17E7 82                    476         ADD  A,D
17E8 47                    477         LD   B,A
17E9 D1                    478         POP  DE
17EA                       479 PEEK@1
17EA ED 78 03              480         IN A,(C):INC BC
17ED 77 23                 481         LD (HL),A:INC HL
17EF 1B 7A B3 20 F6        482         IF DEC(DE)<>0 JR PEEK@1
17F4 C9                    483         RET
17F5 00 00                 484         DS 2
17F5 00 00                 485
17F7                       486 ;------------------------
17F7                       487 MXCNV
17F7 E5                    488         PUSH HL
17F8 C5                    489         PUSH BC
17F9 4F                    490         LD   C,A
17FA 06 00                 491         LD   B,0
17FC 21 16 18              492         LD   HL,TBL
17FF 09                    493         ADD  HL,BC
1800 7E                    494         LD   A,(HL)
1801                       495 MXCNV1
1801 C1                    496         POP  BC
1802 E1                    497         POP  HL
1803 C9                    498         RET
1803 C9                    499
1804                       500 XMCNV
1804 E5                    501         PUSH HL
1805 C5                    502         PUSH BC
1806 4F                    503         LD   C,A
1807 06 00                 504         LD   B,0
1809 21 16 19              505         LD   HL,TBL1
180C 09                    506         ADD  HL,BC
180D 7E                    507         LD   A,(HL)
180E 18 F1                 508         JR   MXCNV1
1810                       509         ;
1810 00 00 00 00 00 00     510         DS 6
1810 00 00 00 00 00 00     511
1816                       512 TBL
1816                       513         ; 8 0 9 1 A 2 B 3 C 4 D 5 E 6 F 7
1816 00 00 00 00 00 00 00  514         DB $00:$00:$00:$00:$00:$00:$00:$00 ;0
181D 00
181E 00 00 00 00 0C 0D 00  515         DB $00:$00:$00:$00:$0C:$0D:$00:$00
1825 00
1826 00 00 00 00 00 00 00  516         DB $00:$00:$00:$00:$00:$00:$00:$00 ;1
182D 00
182E 00 00 00 1B 1C 1D 1E  517         DB $00:$00:$00:$1B:$1C:$1D:$1E:$1F
1835 1F
1836 20 21 22 23 24 25 26  518         DB $20:$21:$22:$23:$24:$25:$26:$27 ;2
183D 27
183E 28 29 2A 2B 2C 2D 2E  519         DB $28:$29:$2A:$2B:$2C:$2D:$2E:$2F
1845 2F
1846 30 31 32 33 34 35 36  520         DB $30:$31:$32:$33:$34:$35:$36:$37 ;3
184D 37
184E 38 39 3A 3B 3C 3D 3E  521         DB $38:$39:$3A:$3B:$3C:$3D:$3E:$3F
1855 3F
1856 40 41 42 43 44 45 46  522         DB $40:$41:$42:$43:$44:$45:$46:$47 ;4
185D 47
185E 48 49 4A 4B 4C 4D 4E  523         DB $48:$49:$4A:$4B:$4C:$4D:$4E:$4F
1865 4F
1866 50 51 52 53 54 55 56  524         DB $50:$51:$52:$53:$54:$55:$56:$57 ;5
186D 57
186E 58 59 5A 5B 5C 5D 5E  525         DB $58:$59:$5A:$5B:$5C:$5D:$5E:$5F
1875 5F
1876 60 61 62 63 64 65 66  526         DB $60:$61:$62:$63:$64:$65:$66:$67 ;6
187D 67
187E 68 69 6A 6B 6C 6D 6E  527         DB $68:$69:$6A:$6B:$6C:$6D:$6E:$6F
1885 6F
1886 70 71 72 73 74 75 76  528         DB $70:$71:$72:$73:$74:$75:$76:$77 ;7
188D 77
188E 78 79 7A 7B 7C 7D 7E  529         DB $78:$79:$7A:$7B:$7C:$7D:$7E:$7F
1895 7F
1896 20 20 20 20 20 20 20  530         DB $20:$20:$20:$20:$20:$20:$20:$7B ;8
189D 7B
189E 20 20 20 20 20 20 20  531         DB $20:$20:$20:$20:$20:$20:$20:$20
18A5 20
18A6 20 20 20 20 20 20 20  532         DB $20:$20:$20:$20:$20:$20:$20:$20 ;9
18AD 20
18AE 20 20 20 20 20 20 20  533         DB $20:$20:$20:$20:$20:$20:$20:$20
18B5 20
18B6 A0 A1 A2 A3 A4 A5 A6  534         DB $A0:$A1:$A2:$A3:$A4:$A5:$A6:$A7 ;$A0
18BD A7
18BE A8 A9 AA AB AC AD AE  535         DB $A8:$A9:$AA:$AB:$AC:$AD:$AE:$AF
18C5 AF
18C6 B0 B1 B2 B3 B4 B5 B6  536         DB $B0:$B1:$B2:$B3:$B4:$B5:$B6:$B7 ;$B0
18CD B7
18CE B8 B9 BA BB BC BD BE  537         DB $B8:$B9:$BA:$BB:$BC:$BD:$BE:$BF
18D5 BF
18D6 C0 C1 C2 C3 C4 C5 C6  538         DB $C0:$C1:$C2:$C3:$C4:$C5:$C6:$C7 ;$C0
18DD C7
18DE C8 C9 CA CB CC CD CE  539         DB $C8:$C9:$CA:$CB:$CC:$CD:$CE:$CF
18E5 CF
18E6 D0 D1 D2 D3 D4 D5 D6  540         DB $D0:$D1:$D2:$D3:$D4:$D5:$D6:$D7 ;$D0
18ED D7
18EE D8 D9 DA DB DC DD DE  541         DB $D8:$D9:$DA:$DB:$DC:$DD:$DE:$DF
18F5 DF
18F6 20 20 20 20 20 20 20  542         DB $20:$20:$20:$20:$20:$20:$20:$20 ;$E0
18FD 20
18FE 20 20 20 20 20 20 20  543         DB $20:$20:$20:$20:$20:$20:$20:$20
1905 20
1906 7D 20 20 20 20 20 20  544         DB $7D:$20:$20:$20:$20:$20:$20:$20 ;$F0
190D 20
190E 20 20 20 20 20 20 20  545         DB $20:$20:$20:$20:$20:$20:$20:$20
1915 20
190E 20 20 20 20 20 20 20  546
1915 20
1916                       547 TBL1
1916                       548         ; 8 0 9 1 A 2 B 3 C 4 D 5 E 6 F 7
1916 00 00 00 00 00 00 00  549         DB $00:$00:$00:$00:$00:$00:$00:$00 ;0
191D 00
191E 00 00 00 00 0C 0D 00  550         DB $00:$00:$00:$00:$0C:$0D:$00:$00
1925 00
1926 00 00 00 00 00 00 00  551         DB $00:$00:$00:$00:$00:$00:$00:$00 ;1
192D 00
192E 00 00 00 00 1C 1D 1E  552         DB $00:$00:$00:$00:$1C:$1D:$1E:$1F
1935 1F
1936 20 21 22 23 24 25 26  553         DB $20:$21:$22:$23:$24:$25:$26:$27 ;2
193D 27
193E 28 29 2A 2B 2C 2D 2E  554         DB $28:$29:$2A:$2B:$2C:$2D:$2E:$2F
1945 2F
1946 30 31 32 33 34 35 36  555         DB $30:$31:$32:$33:$34:$35:$36:$37 ;3
194D 37
194E 38 39 3A 3B 3C 3D 3E  556         DB $38:$39:$3A:$3B:$3C:$3D:$3E:$3F
1955 3F
1956 40 41 42 43 44 45 46  557         DB $40:$41:$42:$43:$44:$45:$46:$47 ;4
195D 47
195E 48 49 4A 4B 4C 4D 4E  558         DB $48:$49:$4A:$4B:$4C:$4D:$4E:$4F
1965 4F
1966 50 51 52 53 54 55 56  559         DB $50:$51:$52:$53:$54:$55:$56:$57 ;5
196D 57
196E 58 59 5A 5B 5C 5D 5E  560         DB $58:$59:$5A:$5B:$5C:$5D:$5E:$5F
1975 5F
1976 60 61 62 63 64 65 66  561         DB $60:$61:$62:$63:$64:$65:$66:$67 ;6
197D 67
197E 68 69 6A 6B 6C 6D 6E  562         DB $68:$69:$6A:$6B:$6C:$6D:$6E:$6F
1985 6F
1986 70 71 72 73 74 75 76  563         DB $70:$71:$72:$73:$74:$75:$76:$77 ;7
198D 77
198E 78 79 7A 87 7C F0 7E  564         DB $78:$79:$7A:$87:$7C:$F0:$7E:$7F
1995 7F
1996 20 20 20 20 20 20 20  565         DB $20:$20:$20:$20:$20:$20:$20:$20 ;8
199D 20
199E 20 20 20 20 20 20 20  566         DB $20:$20:$20:$20:$20:$20:$20:$20
19A5 20
19A6 20 20 20 20 20 20 20  567         DB $20:$20:$20:$20:$20:$20:$20:$20 ;9
19AD 20
19AE 20 20 20 20 20 20 20  568         DB $20:$20:$20:$20:$20:$20:$20:$20
19B5 20
19B6 A0 A1 A2 A3 A4 A5 A6  569         DB $A0:$A1:$A2:$A3:$A4:$A5:$A6:$A7 ;$A
19BD A7
19BE A8 A9 AA AB AC AD AE  570         DB $A8:$A9:$AA:$AB:$AC:$AD:$AE:$AF
19C5 AF
19C6 B0 B1 B2 B3 B4 B5 B6  571         DB $B0:$B1:$B2:$B3:$B4:$B5:$B6:$B7 ;$B0
19CD B7
19CE B8 B9 BA BB BC BD BE  572         DB $B8:$B9:$BA:$BB:$BC:$BD:$BE:$BF
19D5 BF
19D6 C0 C1 C2 C3 C4 C5 C6  573         DB $C0:$C1:$C2:$C3:$C4:$C5:$C6:$C7 ;$C0
19DD C7
19DE C8 C9 CA CB CC CD CE  574         DB $C8:$C9:$CA:$CB:$CC:$CD:$CE:$CF
19E5 CF
19E6 D0 D1 D2 D3 D4 D5 D6  575         DB $D0:$D1:$D2:$D3:$D4:$D5:$D6:$D7 ;$D0
19ED D7
19EE D8 D9 DA DB DC DD DE  576         DB $D8:$D9:$DA:$DB:$DC:$DD:$DE:$DF
19F5 DF
19F6 20 20 20 20 20 20 20  577         DB $20:$20:$20:$20:$20:$20:$20:$20 ;$E0
19FD 20
19FE 20 20 20 20 20 20 20  578         DB $20:$20:$20:$20:$20:$20:$20:$20
1A05 20
1A06 20 20 20 20 20 20 20  579         DB $20:$20:$20:$20:$20:$20:$20:$20 ;$F0
1A0D 20
1A0E 20 20 20 20 20 20 20  580         DB $20:$20:$20:$20:$20:$20:$20:$20
1A15 20
1A16                       581 ;------------------------
1A16                       582 ;** FILE - File discripter set
1A16                       583
1A16                       584 FILE
1A16 CD 2B 1A              585         CALL FNAME
1A19 D5                    586         PUSH DE
1A1A 21 70 1C              587          LD   HL,NAMEBF
1A1D 11 80 14              588          LD   DE,@IBUF
1A20 01 12 00              589          LD   BC,18
1A23 ED B0                 590          LDIR
1A25 D1                    591         POP  DE
1A26 CD 12 1B              592         CALL SPCUT
1A29 B7                    593         OR   A
1A2A C9                    594         RET
1A2A C9                    595
1A2B                       596 FNAME
1A2B 21 70 1C 77 23        597         LD HL,NAMEBF:LD (HL),A:INC HL
1A30 32 1F 29              598         LD   (%FTYPE),A
1A33 CD 95 1A              599         CALL GETDEV
1A36 CD 15 29              600         CALL %DEVCHK
1A39 D8                    601         RET  C
1A3A 32 5D 1F              602         LD (#DSK),A ; Device name set
1A3D                       603 FILE2
1A3D 06 0D CD 86 1A 1A     604         LD B,13:CALL FILE3:LD A,(DE)
1A43 20 03 3E 20 1B        605         IF Z THEN LD A,$20:DEC DE
1A48 FE 2E 20 03 3E 20 1B  606         IF A="." THEN LD A,$20:DEC DE
1A4F 77 13 23              607         LD (HL),A:INC DE:INC HL
1A52 10 EB                 608         DJNZ FILE2+2
1A54 1A                    609         LD   A,(DE)
1A55 FE 2E 20 01 13        610         IF A="." THEN INC DE
1A5A                       611 FILE21
1A5A 06 03 CD 86 1A 1A     612         LD B,3:CALL FILE3:LD A,(DE)
1A60 20 03 3E 20 1B        613         IF Z THEN LD A,$20:DEC DE
1A65 77 13 23              614         LD (HL),A:INC DE:INC HL
1A68 10 F2                 615         DJNZ FILE21+2
1A6A 36 20                 616         LD   (HL),$20
1A6C                       617 ;
1A6C 3A 5D 1F              618         LD   A,(#DSK)
1A6F CD 18 29              619         CALL %TPCHK
1A72 C0                    620         RET  NZ
1A73 FE 53 C8              621         IF A="S" RET
1A76                       622 ;
1A76 21 81 1C              623         LD   HL,NAMEBF+17
1A79 06 11                 624         LD   B,17
1A7B                       625 MZ0DF
1A7B 7E                    626         LD   A,(HL)
1A7C FE 21 D0              627         IF A>=$21 RET
1A7F 3E 0D                 628         LD   A,$0D
1A81 77                    629         LD   (HL),A
1A82 2B                    630         DEC  HL
1A83 10 F6                 631         DJNZ MZ0DF
1A85 C9                    632         RET
1A85 C9                    633
1A86                       634 FILE3
1A86 D5                    635         PUSH DE
1A87 CD 12 1B              636         CALL SPCUT
1A8A 1A                    637         LD   A,(DE)
1A8B D1                    638         POP  DE
1A8C FE 3A C8              639         CP ":" RET Z
1A8F FE 20 30 01 BF        640         IF A<$20 THEN CP A
1A94 C9                    641         RET
1A94 C9                    642
1A95                       643 GETDEV
1A95 CD 12 1B              644         CALL SPCUT
1A98 13                    645         INC  DE
1A99 1A                    646         LD   A,(DE)
1A9A 1B                    647         DEC  DE
1A9B FE 3A 28 04 CD 24 20  648         IF A<>":" THEN CALL #RDVSW RET
1AA2 C9
1AA3                       649         ;
1AA3 1A                    650         LD   A,(DE)
1AA4 13                    651         INC  DE
1AA5 13                    652         INC  DE
1AA6                       653 ;
1AA6                       654 TOUPER  ; a->A Change to upper case
1AA6 FE 61                 655         CP   "a"
1AA8 D8                    656         RET  C
1AA9 FE 7B                 657         CP   "z"+1
1AAB D0                    658         RET  NC
1AAC D6 20                 659         SUB  $20
1AAE C9                    660         RET
1AAE C9                    661
1AAF                       662 FPRNT
1AAF 11 81 14 06 0D        663         LD DE,@NAME:LD B,13
1AB4 1A                    664         LD   A,(DE)
1AB5 FE 20 30 03 3E 20 1B  665         IF A<$20 THEN LD A,$20:DEC DE
1ABC FE 2E 20 02 3E 20     666         IF A="." THEN LD A,$20
1AC2 CD 64 15 13 10 EC     667         CALL PRINT:INC DE:DJNZ FPRNT+5
1AC8                       668 ;
1AC8                       669 FILPR1
1AC8 3E 2E CD 64 15        670         LD A,"." CALL PRINT
1ACD 06 03                 671         LD   B,3
1ACF                       672 FILPR2
1ACF 1A                    673         LD   A,(DE)
1AD0 FE 20 30 03 3E 20 1B  674         IF A<$20 THEN LD A,$20:DEC DE
1AD7 CD 64 15 13 10 F2     675         CALL PRINT:INC DE:DJNZ FILPR2
1ADD CD 44 16              676         CALL PAUSE
1AE0 E2 1A                 677         DW PAU11
1AE2                       678 PAU11
1AE2 C9                    679         RET
1AE2 C9                    680
1AE3                       681 FSAME
1AE3 E6 87                 682         AND  $87
1AE5 47                    683         LD   B,A
1AE6 21 80 14              684         LD   HL,@IBUF
1AE9 7E                    685         LD   A,(HL)
1AEA E6 87                 686         AND  $87
1AEC B8                    687         CP   B
1AED C2 0D 1B              688         JP   NZ,FSKIP
1AF0                       689 ;
1AF0 3A 20 29              690         LD   A,(%DFDV)
1AF3 F5                    691         PUSH AF
1AF4 3A 5D 1F              692         LD   A,(#DSK)
1AF7 32 20 29              693         LD   (%DFDV),A
1AFA CD 2B 1A              694         CALL FNAME
1AFD F1                    695         POP  AF
1AFE 32 20 29              696         LD   (%DFDV),A
1B01 11 80 14              697         LD   DE,@IBUF
1B04 21 70 1C              698         LD   HL,NAMEBF
1B07 06 10                 699         LD   B,16
1B09 CD 3D 1B              700         CALL TCOMP
1B0C C8                    701         RET  Z
1B0D                       702         ;
1B0D                       703 FSKIP
1B0D                       704         ;LD A,(#DSK)
1B0D                       705         ;IF A="S" JP SKIP
1B0D                       706         ;IF A="T" JP SKIP
1B0D 3E 08 B7              707         LD A,8 OR A
1B10 C9                    708         RET
1B10 C9                    709
1B11                       710 CUTLP
1B11 13                    711         INC  DE
1B12                       712 SPCUT
1B12 1A                    713         LD   A,(DE)
1B13 FE 20                 714         CP   $20
1B15 28 FA                 715         JR   Z,CUTLP
1B17 C9                    716         RET
1B17 C9                    717
1B18                       718 ;------------------------
1B18                       719 TROPN
1B18 3A 5D 1F              720         LD   A,(#DSK)
1B1B FE 51 20 04 3E 0B 37  721         IF A="Q" THEN LD A,11 SCF RET
1B22 C9
1B23                       722 TROPN1
1B23 CD 32 1C              723         CALL RDI
1B26 30 01                 724         JR   NC,TROPN2
1B28 C9                    725         RET
1B29                       726 TROPN2
1B29 21 70 1C              727         LD   HL,NAMEBF
1B2C 11 80 14              728         LD   DE,@IBUF
1B2F 06 10                 729         LD   B,16
1B31 1A                    730         LD   A,(DE)
1B32 E6 07                 731         AND  $07
1B34 BE                    732         CP   (HL)
1B35 20 29                 733         JR   NZ,SKIP?
1B37 CD 3D 1B              734         CALL TCOMP
1B3A 20 24                 735         JR   NZ,SKIP?
1B3C C9                    736         RET
1B3C C9                    737
1B3D                       738 TCOMP
1B3D 13                    739         INC  DE
1B3E 23                    740         INC  HL
1B3F 7E                    741         LD   A,(HL)
1B40 FE 21 30 02 AF C9     742         IF A<$21 THEN XOR A RET
1B46                       743 TCOMP1
1B46 7E                    744         LD   A,(HL)
1B47 FE 2E 20 02 3E 20     745         IF A="." THEN LD A," "
1B4D 4F                    746         LD   C,A
1B4E 1A                    747         LD   A,(DE)
1B4F FE 2E 20 02 3E 20     748         IF A="." THEN LD A," "
1B55 B9                    749         CP   C
1B56 C0                    750         RET  NZ
1B57 FE 0D                 751         CP   $0D
1B59 C8                    752         RET  Z
1B5A 23 13                 753         INC HL INC DE
1B5C 10 E8                 754         DJNZ TCOMP1
1B5E AF                    755         XOR  A
1B5F C9                    756         RET
1B5F C9                    757
1B60                       758 SKIP?
1B60 21 71 1C              759         LD   HL,NAMEBF+1
1B63 7E                    760         LD A,(HL) ; Nul ?
1B64 FE 20 C8              761         IF A=$20 RET
1B67 FE 0D C8              762         IF A=$0D RET
1B6A                       763 SKIP
1B6A 3E 05                 764         LD   A,5
1B6C CD EC 0D              765         CALL @CMT
1B6F 3E 08                 766         LD   A,8
1B71 B7                    767         OR   A
1B72 C9                    768         RET
1B72 C9                    769
1B73                       770 TDIR
1B73 CD 32 1C              771         CALL RDI
1B76 38 11                 772         IF C JR TDERR
1B78 21 80 14              773         LD   HL,@IBUF
1B7B 7E                    774         LD   A,(HL)
1B7C CD 12 29              775         CALL P%FNAM
1B7F CD 5B 15              776         CALL NL
1B82 3E 05                 777         LD   A,5
1B84 CD EC 0D              778         CALL @CMT
1B87 18 EA                 779         JR   TDIR
1B89                       780 TDERR
1B89 FE 03 20 03 3D 37 C9  781         IF A=3 THEN DEC A SCF RET
1B90 B7                    782         OR   A
1B91 C9                    783         RET
1B91 C9                    784
1B92                       785 FLGET
1B92 3E 01                 786         LD   A,1   <-- 誌面に印字なし（ダンプ1B92-1B93=3E 01から復元）
1B94 C3 1B 00              787         JP   @INKEY
1B94 C3 1B 00              788
1B97                       789 SCRN
1B97 E5                    790         PUSH HL
1B98 CD AF 1B              791         CALL LOCHK
1B9B 38 10                 792         JR   C,SCRERR
1B9D C5                    793          PUSH BC
1B9E CD 4D 05              794           CALL @ADRC2
1BA1 44 4D                 795           LD   BC,HL
1BA3 ED 78                 796           IN   A,(C)
1BA5 C1                    797          POP  BC
1BA6 FE 20 30 02 3E 20     798         IF A<$20 THEN LD A,$20
1BAC B7                    799         OR   A
1BAD                       800 SCRERR
1BAD E1                    801         POP  HL
1BAE C9                    802         RET
1BAE C9                    803
1BAF                       804 LOCHK
1BAF C5                    805         PUSH BC
1BB0 47                    806         LD   B,A
1BB1 3A 07 00              807         LD   A,(@WIDTH)
1BB4 3D                    808         DEC  A
1BB5 BD                    809         CP   L
1BB6 38 0A                 810         JR   C,LCERR
1BB8 3A 5B 1F              811         LD   A,(#MXLIN)
1BBB 3D                    812         DEC  A
1BBC BC                    813         CP   H
1BBD 38 03                 814         JR   C,LCERR
1BBF 78                    815         LD   A,B
1BC0 C1                    816         POP  BC
1BC1 C9                    817         RET
1BC1 C9                    818
1BC2                       819 LCERR
1BC2 3E 0E                 820         LD   A,14
1BC4 C1                    821         POP  BC
1BC5 C9                    822         RET
1BC5 C9                    823
1BC6                       824 CSR
1BC6 2A 0E 00 C9           825         LD HL,(@DSPXY) RET
1BC6 2A 0E 00 C9           826
1BCA                       827 LOC
1BCA CD AF 1B              828         CALL LOCHK
1BCD D8                    829         RET  C
1BCE 22 0E 00 C9           830         LD (@DSPXY),HL RET
1BCE 22 0E 00 C9           831
1BD2                       832 BOOT
1BD2 21 D3 00              833         LD   HL,$00D3
1BD5 22 FE FF              834         LD   ($FFFE),HL
1BD8 3E 1D                 835         LD   A,$1D
1BDA C3 FE FF              836         JP   $FFFE
1BDA C3 FE FF              837
1BDD                       838 INP
1BDD C5                    839         PUSH BC
1BDE 06 00                 840         LD   B,0
1BE0 ED 78                 841         IN   A,(C)
1BE2 C1                    842         POP  BC
1BE3 C9                    843         RET
1BE3 C9                    844
1BE4                       845 OUT
1BE4 C5                    846         PUSH BC
1BE5 06 00                 847         LD   B,0
1BE7 ED 79                 848         OUT  (C),A
1BE9 C1                    849         POP  BC
1BEA C9                    850         RET
1BEA C9                    851
1BEB                       852 WIDCH
1BEB CD 4D 00              853         CALL @WIDCH
1BEE 3A 07 00              854         LD   A,(@WIDTH)
1BF1 32 5C 1F              855         LD   (#WIDTH),A
1BF4 C9                    856         RET
1BF4 C9                    857
1BF5                       858 ;------------------------
1BF5                       859 PCOLD
1BF5 21 10 1C              860         LD   HL,SCRLDAT
1BF8 11 6A 06              861         LD   DE,IOSCRL
1BFB 01 18 00              862         LD   BC,$18
1BFE ED B0                 863         LDIR
1C00 21 00 00              864         LD   HL,0
1C03 22 EE 06              865         LD   ($06EE),HL
1C06 22 89 06              866         LD   ($0689),HL
1C09 22 97 08              867         LD   ($0897),HL
1C0C                       868         ;
1C0C 21 00 15              869         LD   HL,COLD
1C0F C9                    870         RET
1C10                       871         ;
1C10                       872 SCRLDAT
1C10 CB E0 D9 CB E0 D9 ED  873         DB $CB:$E0:$D9:$CB:$E0:$D9:$ED:$78
1C17 78
1C18 03 D9 ED 79 03 1D 20  874         DB $03:$D9:$ED:$79:$03:$1D:$20:$F5
1C1F F5
1C20 00 00 00 00 00 00 00  875         DS 8
1C27 00
1C20 00 00 00 00 00 00 00  876
1C27 00
1C28                       877 ;------------------------
1C28                       878 WRI
1C28 CD BD 16              879         CALL WRISB
1C2B 18 0D                 880         JR   SETER
1C2B 18 0D                 881
1C2D                       882 TWRD
1C2D CD EA 16              883         CALL TWRDSB
1C30 18 08                 884         JR   SETER
1C30 18 08                 885
1C32                       886 RDI
1C32 CD 00 17              887         CALL RDISB
1C35 18 03                 888         JR   SETER
1C35 18 03                 889
1C37                       890 TRDD
1C37 CD 2E 17              891         CALL TRDDSB
1C3A                       892 SETER
1C3A D0                    893         RET  NC
1C3B E5                    894         PUSH HL
1C3C 21 49 1C              895          LD   HL,ERRTBL
1C3F 3D                    896         DEC  A
1C40 85                    897          ADD  A,L
1C41 6F                    898          LD   L,A
1C42 30 01 24              899          IF C THEN INC H
1C45 7E                    900          LD   A,(HL)
1C46 E1                    901         POP  HL
1C47 37                    902         SCF
1C48 C9                    903         RET
1C49                       904 ERRTBL
1C49 01 01 02 04 01        905         DB 1:1:2:4:1
1C49 01 01 02 04 01        906
1C4E                       907 TPACH
1C4E 3A 5D 1F              908         LD   A,(#DSK)
1C51 FE 51                 909         CP   'Q'
1C53 20 06                 910         JR   NZ,TPACH1
1C55 3E 02                 911         LD   A,2
1C57 E1                    912         POP  HL
1C58 E1                    913         POP  HL
1C59 37                    914         SCF
1C5A C9                    915         RET
1C5B                       916 TPACH1
1C5B FE 54                 917         CP   'T'
1C5D C0                    918         RET  NZ
1C5E AF                    919         XOR  A
1C5F C9                    920         RET
1C5F C9                    921
1C60                       922 PATCH
1C60 CD 2C 16              923         CALL GETKY
1C63 B7                    924         OR   A
1C64 20 FA                 925         JR   NZ,PATCH
1C66 C3 3D 16              926         JP   INKEY
1C66 C3 3D 16              927
1C69                       928 PGETL
1C69 AF                    929         XOR  A
1C6A 32 50 15              930         LD   (@PRCNT),A
1C6D C3 03 00              931         JP   @GETL
1C6D C3 03 00              932
1C70 00 00 00 00 00 00 00  933 NAMEBF  DS 18
1C77 00 00 00 00 00 00 00
1C7E 00 00 00 00
1C82                       934 ;------------------------
1F5B                       935          ORG $1F5B
1F5B                       936
1F5B 19                    937 #MXLIN  DB 25
1F5C 28                    938 #WIDTH  DB 40
1F5D 41                    939 #DSK    DM "A"
1F5E 0E 00                 940 #FATPS  DW $000E
1F60 10 00                 941 #DIRPS  DW $0010
1F62 00 2E                 942 #FATBF  DW $2E00
1F64 00 2F                 943 #DTBUF  DW $2F00
1F66 50                    944 #MXTRK  DB $50
1F67 00                    945 #DIRNO  DS 1
1F68 00 C0                 946 #WKSIZ  DW $C000
1F6A 00 FF                 947 #MEMAX  DW @MEMAX
1F6C 00 00                 948 #STKAD  DW @STACK
1F6E 00 00                 949 #EXADR  DW 0
1F70 00 00                 950 #DTADR  DW 0
1F72 00 00                 951 #SIZE   DW 0
1F74 80 14                 952 #IBFAD  DW @IBUF
1F76 00 FF                 953 #KBFAD  DW @KBUF
1F78 0E 00                 954 #XYADR  DW @DSPXY
1F7A 50 15                 955 #PRCNT  DW @PRCNT
1F7C 00                    956 #LPSW   DB 0
1F7D 00                    957 #DVSW   DB 0
1F7E FA 1F                 958 #USR    DW #HOT
1F80 E1                    959 #GETPC  POP  HL
1F81 E9                    960 [HL]    JP   (HL)
1F81 E9                    961
1F8E                       962          ORG $1F8E
1F8E                       963
1F8E C3 00 10              964 #MON    JP   @MON
1F91 C3 C3 17              965 #PEEK@  JP   PEEK
1F94 C3 C3 17              966 #PEEK   JP   PEEK
1F97 C3 B6 17              967 #POKE@  JP   POKE
1F9A C3 B6 17              968 #POKE   JP   POKE
1F9D C3 AF 1A              969 #FPRNT  JP   FPRNT
1FA0 C3 E3 1A              970 #FSAME  JP   FSAME
1FA3 C3 16 1A              971 #FILE   JP   FILE
1FA6 C3 4F 23              972 #RDD    JP   RDD
1FA9 C3 7C 23              973 #FCB    JP GETFCB ;#RDI
1FAC C3 2D 23              974 #WRD    JP   WRD
1FAF C3 B3 22              975 #WOPEN  JP WOPEN ;#WRI
1FB2 C3 B4 16              976 #HLHEX  JP   HLHEX
1FB5 C3 9D 16              977 #AHEX   JP   AHEX
1FB8 C3 8D 16              978 #HEX    JP   HEX
1FBB C3 83 16              979 #ASC    JP   ASC
1FBE C3 6F 16              980 #PRTHL  JP   PRTHL
1FC1 C3 74 16              981 #PRTHX  JP   PRTHX
1FC4 C3 63 16              982 #BELL   JP   BELL
1FC7 C3 44 16              983 #PAUSE  JP   PAUSE
1FCA C3 3D 16              984 #INKEY  JP   INKEY
1FCD C3 4A 00              985 #BRKEY  JP   @BRKEY
1FD0 C3 2C 16              986 #GETKY  JP   GETKY
1FD3 C3 10 16              987 #GETL   JP   GETL
1FD6 C3 09 16              988 #LPTOF  JP   LPTOF
1FD9 C3 01 16              989 #LPTON  JP   LPTON
1FDC C3 BF 15              990 #LPRNT  JP   LPRNT
1FDF C3 B2 15              991 #TAB    JP   TAB
1FE2 C3 A5 15              992 #MPRNT  JP   MPRNT
1FE5 C3 96 15              993 #MSX    JP   MSX
1FE8 C3 89 15              994 #MSG    JP   MSG
1FEB C3 5B 15              995 #NL     JP   NL
1FEE C3 56 15              996 #LTNL   JP   LTNL
1FF1 C3 51 15              997 #PRNTS  JP   PRNTS
1FF4 C3 64 15              998 #PRINT  JP   PRINT
1FF7 C3 4C 15              999 #VER    JP   VER
1FFA C3 00 21             1000 #HOT    JP   %HOT
1FFD C3 00 15             1001 #COLD   JP   COLD
2000                      1002 ;---- $2000 ----
2000 C3 44 25             1003 #DRDSB  JP   DSKRED
2003 C3 5A 25             1004 #DWTSB  JP   DSKWRT
2006 C3 19 24             1005 #DIR    JP   DIR
2009 C3 FA 22             1006 #ROPEN  JP   ROPEN
200C C3 08 25             1007 #SET    JP   SET
200F C3 26 25             1008 #RESET  JP   RESET
2012 C3 AC 24             1009 #NAME   JP   NAME
2015 C3 77 24             1010 #KILL   JP   KILL
2018 C3 C6 1B             1011 #CSR    JP   CSR
201B C3 97 1B             1012 #SCRN   JP   SCRN
201E C3 CA 1B             1013 #LOC    JP   LOC
2021 C3 92 1B             1014 #FLGET  JP   FLGET
2024 C3 AD 25             1015 #RDVSW  JP   RDVSW
2027 C3 C9 25             1016 #SDVSW  JP   SDVSW
202A C3 DD 1B             1017 #INP    JP   INP
202D C3 E4 1B             1018 #OUT    JP   OUT
2030 C3 EB 1B             1019 #WIDCH  JP   WIDCH
2033 C3 6C 28             1020 #ERROR  JP   ERROR
2036 C3 D2 1B             1021 #BOOT   JP   BOOT
2036 C3 D2 1B             1022
2039                      1023 ;-----------------------------
2039                      1024 ; INTERNAL JUMP TAB. & WORK
2039                      1025 ;-----------------------------
2900                      1026          ORG $2900
2900                      1027 ;
2900 C3 32 1C             1028 %RDI    JP   RDI
2903 C3 18 1B             1029 %TROPN  JP   TROPN
2906 C3 28 1C             1030 %WRI    JP   WRI
2909 C3 2D 1C             1031 %TWRD   JP   TWRD
290C C3 37 1C             1032 %TRDD   JP   TRDD
290F C3 73 1B             1033 %TDIR   JP   TDIR
2912 C3 E3 27             1034 P%FNAM  JP   P#FNAM
2915 C3 51 28             1035 %DEVCHK JP   DEVCHK
2918 C3 63 28             1036 %TPCHK  JP   TPCHK
291B 00 00 00             1037         DS 3
291E                      1038 ;
291E 00                   1039 %OPNFG  DS 1
291F 00                   1040 %FTYPE  DS 1
2920 41                   1041 %DFDV   DM "A"
2921 00 00 00 00 00 00 00 1042         DS 9
2928 00 00
292A                      1043 ;
292A                      1044 %PARSC
292A E5                   1045         PUSH HL
292B 2A 92 14 22 72 1F    1046         LD HL,(@SIZE):LD (#SIZE),HL
2931 2A 94 14 22 70 1F    1047         LD HL,(@DTADR):LD (#DTADR),HL
2937 2A 96 14 22 6E 1F    1048         LD HL,(@EXADR):LD (#EXADR),HL
293D E1                   1049         POP  HL
293E C9                   1050         RET
293E C9                   1051
293F                      1052 %PARCS
293F E5                   1053         PUSH HL
2940 2A 72 1F 22 92 14    1054         LD HL,(#SIZE):LD (@SIZE),HL
2946 2A 6E 1F 22 96 14    1055         LD HL,(#EXADR):LD (@EXADR),HL
294C 2A 70 1F 22 94 14    1056         LD HL,(#DTADR):LD (@DTADR),HL
2952 E1                   1057         POP  HL
2953 C9                   1058         RET
```

## 5. ダンプリスト

- 誌面と同じく「アドレス＋8バイト＋:行チェックサム」、16行ごとに区切り線とSUM行（各桁の縦合計：総合計）を置いた。
- 誌面の段組み（ページ・段）ごとに区切って再現した。リスト1-Aで色の付いた変更・追加部分の網掛けは再現していない。
- 行チェックサム＝8バイトの和の下位8ビット、SUM行＝16行分の各桁の和の下位8ビット、SUM行末尾＝8桁の和の下位8ビット。すべて検算済み。

### リスト1-A　X1/X1turboメイン部（色の付いた部分と17CFH～が"MACE"からの変更・追加部分）

**誌面46ページ・第1段**

```
1500 CD F5 1B 22 2B 01 3E 50 :B9
1508 CD 4D 00 01 00 10 AF ED :C7
1510 79 04 ED 79 04 ED 79 32 :7F
1518 90 0E 32 7C 1F 32 7D 1F :39
1520 32 50 15 3C 32 A5 0E 32 :EA
1528 66 03 CD E2 1F 0C 3C 3C :BB
1530 3C 3C 3C 20 53 2D 4F 53 :F6
1538 20 20 53 57 4F 52 44 20 :EF
1540 3E 3E 3E 3E 3E 20 0D 00 :63
1548 2A 7E 1F E9 21 20 20 C9 :DA
1550 00 F5 3E 20 18 0F F5 3E :AD
1558 0D 18 0A F5 3A 50 15 B7 :7A
1560 20 F5 F1 C9 F5 CD 04 18 :AD
1568 F5 FE 0D 3A 50 15 20 02 :C1
1570 3E FF 3C 32 50 15 3A 7C :C6
1578 1F B7 28 05 F1 F5 CD BF :75
--------------------------------
SUM: 7E 75 B2 23 78 EB 22 82 :CF

1580 15 F1 F5 CD 13 00 F1 F1 :BD
1588 C9 F5 D5 1A FE 0D 28 12 :F2
1590 CD 64 15 13 18 F5 F5 D5 :30
1598 1A B7 28 06 CD 64 15 13 :58
15A0 18 F6 D1 F1 C9 E3 7E 23 :1D
15A8 B7 20 02 E3 C9 CD 64 15 :CB
15B0 18 F4 3A 50 15 90 3F D8 :52
15B8 CD 51 15 3C 20 FA C9 E5 :37
15C0 D5 C5 F5 FE 0D 20 02 3E :FA
15C8 0A 5F 16 10 21 00 00 01 :B1
15D0 01 1A ED 78 E6 08 28 12 :A8
15D8 2B 7C B5 20 F5 15 20 F2 :98
15E0 AF 32 7C 1F F1 37 C1 D1 :36
15E8 E1 C9 0D 7B FE 0D 20 02 :5F
15F0 3E 0A ED 79 0E 03 3E 0E :0B
15F8 ED 79 3C ED 79 F1 B7 18 :C8
--------------------------------
SUM: 3F 94 88 06 3C 15 2D 1C :FB

1600 E5 F5 3E 01 32 7C 1F F1 :D7
1608 C9 F5 AF 32 7C 1F F1 C9 :F4
1610 CD 69 1C 30 09 EB 36 1B :C7
1618 23 36 00 2B EB C9 D5 1A :27
1620 B7 20 02 D1 C9 CD F7 17 :4E
1628 12 13 18 F3 3E 00 CD 1B :56
1630 00 B7 C8 FE 03 20 03 3E :E1
1638 1B C9 C3 F7 17 CD 2C 16 :C4
1640 B7 28 FA C9 CD 4A 00 28 :E1
```

**誌面46ページ・第2段**

```
1648 0E CD 2C 16 FE 20 20 0E :69
1650 CD 60 1C FE 1B 20 07 E3 :6C
1658 7E 23 66 6F E3 C9 E3 23 :28
1660 23 E3 C9 E5 D5 C5 F5 CD :10
1668 F7 07 F1 C1 D1 E1 C9 7C :A7
1670 CD 74 16 7D F5 0F 0F 0F :F6
1678 0F CD 7D 16 F1 CD 83 16 :C6
--------------------------------
SUM: 88 DF A3 CC 18 DE 68 1F :53

1680 C3 64 15 E6 0F F6 30 FE :55
1688 3A D8 C6 07 C9 D6 30 D8 :86
1690 FE 0A 38 07 FE 11 D8 D6 :04
1698 07 FE 10 3F C9 C5 1A 13 :0F
16A0 CD 8D 16 38 0D 0F 0F 0F :E2
16A8 0F 4F 1A 13 CD 8D 16 38 :33
16B0 01 B1 C1 C9 CD 9D 16 67 :23
16B8 D4 9D 16 6F C9 2A 72 1F :7A
16C0 22 92 14 2A 6E 1F 22 96 :37
16C8 14 2A 70 1F 22 94 14 21 :B8
16D0 80 14 01 20 00 CD 4E 1C :EC
16D8 B7 20 06 01 80 00 CD 44 :6F
16E0 17 CD 3B 00 CD AE 17 C3 :74
16E8 79 17 2A 70 1F ED 4B 72 :F3
16F0 1F CD 4E 1C B7 CC 44 17 :34
16F8 CD 3E 00 CD AE 17 18 79 :2E
--------------------------------
SUM: 9C 4D 68 79 70 03 0E 68 :B3

1700 21 80 14 CD 4E 1C 01 20 :0D
1708 00 B7 20 06 01 80 00 CD :2B
1710 44 17 CD 41 00 CD AE 17 :FB
1718 E5 2A 92 14 22 72 1F 2A :92
1720 94 14 22 70 1F 2A 96 14 :2D
1728 22 6E 1F E1 18 4B 2A 70 :8D
1730 1F ED 4B 72 1F CD 4E 1C :1F
1738 B7 CC 44 17 CD 44 00 CD :BC
1740 AE 17 18 35 E5 21 94 0D :B9
1748 36 24 21 9D 0D 36 1B 21 :97
1750 AF 0D 36 4C 21 B8 0D 36 :5A
1758 43 21 C0 0D 36 34 21 F0 :AC
1760 0C 36 8A 21 FB 0C 36 A5 :CF
1768 21 04 0D 36 8A 21 3B 0D :5B
1770 36 28 21 4E 0D 36 20 E1 :11
1778 C9 E5 21 94 0D 36 20 21 :E7
--------------------------------
SUM: D8 63 6B 66 7C 3D 6A A3 :D2
```

**誌面46ページ・第3段**

```
1780 9D 0D 36 18 21 AF 0D 36 :0B
1788 44 21 B8 0D 36 3C 21 C0 :7D
1790 0D 36 2E 21 F0 0C 36 A5 :69
1798 21 FB 0C 36 8A 21 04 0D :1A
17A0 36 A5 21 3B 0D 36 20 21 :BB
17A8 4E 0D 36 28 E1 C9 F5 3E :96
17B0 01 CD EC 0D F1 C9 E5 C5 :2B
17B8 01 00 40 09 44 4D ED 79 :41
17C0 C1 E1 C9 E5 C5 01 00 40 :56
17C8 09 44 4D ED 78 18 F1 C5 :CD
17D0 4B 3E 40 82 47 D1 7E 23 :04
17D8 ED 79 03 1B 7A B3 20 F6 :C7
17E0 C9 00 00 C5 4B 3E 40 82 :D9
17E8 47 D1 ED 78 03 77 23 1B :35
17F0 7A B3 20 F6 C9 00 00 E5 :F1
17F8 C5 4F 06 00 21 16 18 09 :72
--------------------------------
SUM: E6 8D 17 97 2A 95 59 EE :27

1800 7E C1 E1 C9 E5 C5 4F 06 :E8
1808 00 21 16 19 09 7E 18 F1 :E0
1810 00 00 00 00 00 00 00 00 :00
1818 00 00 00 00 00 00 00 00 :00
1820 00 00 0C 0D 00 00 00 00 :19
1828 00 00 00 00 00 00 00 00 :00
1830 00 1B 1C 1D 1E 1F 20 21 :D2
1838 22 23 24 25 26 27 28 29 :2C
1840 2A 2B 2C 2D 2E 2F 30 31 :6C
1848 32 33 34 35 36 37 38 39 :AC
1850 3A 3B 3C 3D 3E 3F 40 41 :EC
1858 42 43 44 45 46 47 48 49 :2C
1860 4A 4B 4C 4D 4E 4F 50 51 :6C
1868 52 53 54 55 56 57 58 59 :AC
1870 5A 5B 5C 5D 5E 5F 60 61 :EC
1878 62 63 64 65 66 67 68 69 :2C
--------------------------------
SUM: D0 58 83 79 82 E1 0F A9 :3F

1880 6A 6B 6C 6D 6E 6F 70 71 :6C
1888 72 73 74 75 76 77 78 79 :AC
1890 7A 7B 7C 7D 7E 7F 20 20 :2B
1898 20 20 20 20 20 7B 20 20 :5B
18A0 20 20 20 20 20 20 20 20 :00
18A8 20 20 20 20 20 20 20 20 :00
18B0 20 20 20 20 20 20 A0 A1 :01
18B8 A2 A3 A4 A5 A6 A7 A8 A9 :2C
18C0 AA AB AC AD AE AF B0 B1 :6C
```

**誌面47ページ・第1段**

```
18C8 B2 B3 B4 B5 B6 B7 B8 B9 :AC
18D0 BA BB BC BD BE BF C0 C1 :EC
18D8 C2 C3 C4 C5 C6 C7 C8 C9 :2C
18E0 CA CB CC CD CE CF D0 D1 :6C
18E8 D2 D3 D4 D5 D6 D7 D8 D9 :AC
18F0 DA DB DC DD DE DF 20 20 :6B
18F8 20 20 20 20 20 20 20 20 :00
--------------------------------
SUM: E6 F1 FC 07 12 78 88 92 :7E

1900 20 20 20 20 20 20 7D 20 :5D
1908 20 20 20 20 20 20 20 20 :00
1910 20 20 20 20 20 20 00 00 :C0
1918 00 00 00 00 00 00 00 00 :00
1920 00 00 0C 0D 00 00 00 00 :19
1928 00 00 00 00 00 00 00 00 :00
1930 00 00 1C 1D 1E 1F 20 21 :B7
1938 22 23 24 25 26 27 28 29 :2C
1940 2A 2B 2C 2D 2E 2F 30 31 :6C
1948 32 33 34 35 36 37 38 39 :AC
1950 3A 3B 3C 3D 3E 3F 40 41 :EC
1958 42 43 44 45 46 47 48 49 :2C
1960 4A 4B 4C 4D 4E 4F 50 51 :6C
1968 52 53 54 55 56 57 58 59 :AC
1970 5A 5B 5C 5D 5E 5F 60 61 :EC
1978 62 63 64 65 66 67 68 69 :2C
--------------------------------
SUM: B2 BB EC F7 F4 FE 45 F2 :79

1980 6A 6B 6C 6D 6E 6F 70 71 :6C
1988 72 73 74 75 76 77 78 79 :AC
1990 7A 87 7C F0 7E 7F 20 20 :AA
1998 20 20 20 20 20 20 20 20 :00
19A0 20 20 20 20 20 20 20 20 :00
19A8 20 20 20 20 20 20 20 20 :00
19B0 20 20 20 20 20 20 A0 A1 :01
19B8 A2 A3 A4 A5 A6 A7 A8 A9 :2C
19C0 AA AB AC AD AE AF B0 B1 :6C
19C8 B2 B3 B4 B5 B6 B7 B8 B9 :AC
19D0 BA BB BC BD BE BF C0 C1 :EC
19D8 C2 C3 C4 C5 C6 C7 C8 C9 :2C
19E0 CA CB CC CD CE CF D0 D1 :6C
19E8 D2 D3 D4 D5 D6 D7 D8 D9 :AC
19F0 DA DB DC DD DE DF 20 20 :6B
19F8 20 20 20 20 20 20 20 20 :00
--------------------------------
SUM: E6 FD FC 7A 12 1D 88 92 :A2

1A00 20 20 20 20 20 20 20 20 :00
1A08 20 20 20 20 20 20 20 20 :00
1A10 20 20 20 20 20 20 CD 2B :B8
1A18 1A D5 21 70 1C 11 80 14 :41
1A20 01 12 00 ED B0 D1 CD 12 :60
1A28 1B B7 C9 21 70 1C 77 23 :E2
1A30 32 1F 29 CD 95 1A CD 15 :D8
1A38 29 D8 32 5D 1F 06 0D CD :8F
1A40 86 1A 1A 20 03 3E 20 1B :56
1A48 FE 2E 20 03 3E 20 1B 77 :3F
1A50 13 23 10 EB 1A FE 2E 20 :97
1A58 01 13 06 03 CD 86 1A 1A :A4
1A60 20 03 3E 20 1B 77 13 23 :49
1A68 10 F2 36 20 3A 5D 1F CD :DB
1A70 18 29 C0 FE 53 C8 21 81 :BC
1A78 1C 06 11 7E FE 21 D0 3E :DE
--------------------------------
SUM: ED 97 3A D5 1E 1D 51 11 :30

1A80 0D 77 2B 10 F6 C9 D5 CD :20
1A88 12 1B 1A D1 FE 3A C8 FE :16
1A90 20 30 01 BF C9 CD 12 1B :D3
1A98 13 1A 1B FE 3A 28 04 CD :79
1AA0 24 20 C9 1A 13 13 FE 61 :AC
1AA8 D8 FE 7B D0 D6 20 C9 11 :F1
```

**誌面47ページ・第2段**

```
1AB0 81 14 06 0D 1A FE 20 30 :10
1AB8 03 3E 20 1B FE 2E 20 02 :CA
1AC0 3E 20 CD 64 15 13 10 EC :B3
1AC8 3E 2E CD 64 15 06 03 1A :D5
1AD0 FE 20 30 03 3E 20 1B CD :97
1AD8 64 15 13 10 F2 CD 44 16 :B5
1AE0 E2 1A C9 E6 87 47 21 80 :1A
1AE8 14 7E E6 87 B8 C2 0D 1B :A1
1AF0 3A 20 29 F5 3A 5D 1F 32 :60
1AF8 20 29 CD 2B 1A F1 32 20 :9E
--------------------------------
SUM: 00 B0 4D 18 E5 B4 AB 2D :86

1B00 29 11 80 14 21 70 1C 06 :81
1B08 10 CD 3D 1B C8 3E 08 B7 :FA
1B10 C9 13 1A FE 20 28 FA C9 :FF
1B18 3A 5D 1F FE 51 20 04 3E :67
1B20 0B 37 C9 CD 32 1C 30 01 :57
1B28 C9 21 70 1C 11 80 14 06 :21
1B30 10 1A E6 07 BE 20 29 CD :EB
1B38 3D 1B 20 24 C9 13 23 7E :19
1B40 FE 21 30 02 AF C9 7E FE :45
1B48 2E 20 02 3E 20 4F 1A FE :15
1B50 2E 20 02 3E 20 B9 C0 FE :25
1B58 0D C8 23 13 10 E8 AF C9 :7B
1B60 21 71 1C 7E FE 20 C8 FE :10
1B68 0D C8 3E 05 CD EC 0D 3E :1C
1B70 08 B7 C9 CD 32 1C 38 11 :EC
1B78 21 80 14 7E CD 12 29 CD :08
--------------------------------
SUM: 1B 74 C3 9E ED B8 EF F3 :77

1B80 5B 15 3E 05 CD EC 0D 18 :91
1B88 EA FE 03 20 03 3D 37 C9 :4B
1B90 B7 C9 3E 01 C3 1B 00 E5 :82
1B98 CD AF 1B 38 10 C5 CD 4D :BE
1BA0 05 44 4D ED 78 C1 FE 20 :DA
1BA8 30 02 3E 20 B7 E1 C9 C5 :B6
1BB0 47 3A 07 00 3D BD 38 0A :C4
1BB8 3A 5B 1F 3D BC 38 03 78 :60
1BC0 C1 C9 3E 0E C1 C9 2A 0E :98
1BC8 00 C9 CD AF 1B D8 22 0E :68
1BD0 00 C9 21 D3 00 22 FE FF :DC
1BD8 3E 1D C3 FE FF C5 06 00 :E6
1BE0 ED 78 C1 C9 C5 06 00 ED :A7
1BE8 79 C1 C9 CD 4D 00 3A 07 :5E
1BF0 00 32 5C 1F C9 21 10 1C :C3
1BF8 11 6A 06 01 18 00 ED B0 :37
--------------------------------
SUM: F5 B3 26 EC 99 4F 9A 55 :91

1C00 21 00 00 22 EE 06 22 89 :E2
1C08 06 22 97 08 21 00 15 C9 :C6
1C10 CB E0 D9 CB E0 D9 ED 78 :6D
1C18 03 D9 ED 79 03 1D 20 F5 :77
1C20 00 00 00 00 00 00 00 00 :00
1C28 CD BD 16 18 0D CD EA 16 :92
1C30 18 08 CD 00 17 18 03 CD :EC
1C38 2E 17 D0 E5 21 49 1C 3D :BD
1C40 85 6F 30 01 24 7E E1 37 :DF
1C48 C9 01 01 02 04 01 3A 5D :69
1C50 1F FE 51 20 06 3E 02 E1 :B5
1C58 E1 37 C9 FE 54 C0 AF C9 :6B
1C60 CD 2C 16 B7 20 FA C3 3D :E0
1C68 16 AF 32 50 15 C3 03 00 :22
1C70 00 00 00 00 00 00 00 00 :00
1C78 00 00 00 00 00 00 00 00 :00
--------------------------------
SUM: 39 37 A3 93 EE 64 DF 5A :31

1C80 00 00 00 00 00 00 00 00 :00
1C88 00 00 00 00 00 00 00 00 :00
1C90 00 00 00 00 00 00 00 00 :00
1C98 00 00 00 00 00 00 00 00 :00
1CA0 00 00 00 00 00 00 00 00 :00
1CA8 00 00 00 00 00 00 00 00 :00

以下1F00まで00


1F00 00 00 00 00 00 00 00 00 :00
1F08 00 00 00 00 00 00 00 00 :00
1F10 00 00 00 00 00 00 00 00 :00
```

**誌面47ページ・第3段**

```
1F18 00 00 00 00 00 00 00 00 :00
1F20 00 00 00 00 00 00 00 00 :00
1F28 00 00 00 00 00 00 00 00 :00
1F30 00 00 00 00 00 00 00 00 :00
1F38 00 00 00 00 00 00 00 00 :00
1F40 00 00 00 00 00 00 00 00 :00
1F48 00 00 00 00 00 00 00 00 :00
1F50 00 00 00 00 00 00 00 00 :00
1F58 00 00 00 19 28 41 0E 00 :90
1F60 10 00 00 2E 00 2F 50 00 :BD
1F68 00 C0 00 FF 00 00 00 00 :BF
1F70 00 00 00 00 80 14 00 FF :93
1F78 0E 00 50 15 00 00 FA 1F :8C
--------------------------------
SUM: 1E C0 50 5B A8 84 58 1E :2B

1F80 E1 E9 00 00 00 00 00 00 :CA
1F88 00 00 00 00 00 00 C3 00 :C3
1F90 10 C3 C3 17 C3 C3 17 C3 :0D
1F98 B6 17 C3 B6 17 C3 AF 1A :E9
1FA0 C3 E3 1A C3 16 1A C3 4F :C5
1FA8 23 C3 7C 23 C3 2D 23 C3 :5B
1FB0 B3 22 C3 B4 16 C3 9D 16 :D8
1FB8 C3 8D 16 C3 83 16 C3 6F :F4
1FC0 16 C3 74 16 C3 63 16 C3 :62
1FC8 44 16 C3 3D 16 C3 4A 00 :7D
1FD0 C3 2C 16 C3 10 16 C3 09 :BA
1FD8 16 C3 01 16 C3 BF 15 C3 :4A
1FE0 B2 15 C3 A5 15 C3 96 15 :B2
1FE8 C3 89 15 C3 5B 15 C3 56 :AD
1FF0 15 C3 51 15 C3 64 15 C3 :3D
1FF8 4C 15 C3 00 21 C3 00 15 :1D
--------------------------------
SUM: 0C 56 2F D3 4C A0 75 46 :0B

2000 C3 44 25 C3 5A 25 C3 19 :4A
2008 24 C3 FA 22 C3 08 25 C3 :B6
2010 26 25 C3 AC 24 C3 77 24 :3C
2018 C3 C6 1B C3 97 1B C3 CA :A6
2020 1B C3 92 1B C3 AD 25 C3 :E3
2028 C9 25 C3 DD 1B C3 E4 1B :6B
2030 C3 EB 1B C3 6C 28 C3 D2 :B5
2038 1B 00 00 00 00 00 00 00 :1B
2040 00 00 00 00 00 00 00 00 :00
2048 00 00 00 00 00 00 00 00 :00
2050 00 00 00 00 00 00 00 00 :00
2058 00 00 00 00 00 00 00 00 :00
2060 00 00 00 00 00 00 00 00 :00
2068 00 00 00 00 00 00 00 00 :00
2070 00 00 00 00 00 00 00 00 :00
2078 00 00 00 00 00 00 00 00 :00
--------------------------------
SUM: 92 C5 6D 0F 22 A3 EE 7A :00

2900 C3 32 1C C3 18 1B C3 28 :F2
2908 1C C3 2D 1C C3 37 1C C3 :01
2910 73 1B C3 E3 27 C3 51 28 :97
2918 C3 63 28 00 00 00 00 00 :4E
2920 41 00 00 00 00 00 00 00 :41
2928 00 00 E5 2A 92 14 22 72 :49
2930 1F 2A 94 14 22 70 1F 2A :CC
2938 96 14 22 6E 1F E1 C9 E5 :E8
2940 2A 72 1F 22 92 14 2A 6E :1B
2948 1F 22 96 14 2A 70 1F 22 :C6
2950 94 14 E1 C9 00 00 00 00 :52
2958 00 00 00 00 00 00 00 00 :00
2960 00 00 00 00 00 00 00 00 :00
2968 00 00 00 00 00 00 00 00 :00
2970 00 00 00 00 00 00 00 00 :00
2978 00 00 00 00 00 00 00 00 :00
--------------------------------
SUM: E8 59 65 6D 91 FE 83 24 :49
```

### リスト1-D　全機種共通DOSモジュール

**誌面50ページ・第1段**

```
2100 ED 7B 6C 1F CD D6 1F 3E :F3
2108 23 CD F4 1F ED 5B 76 1F :E0
2110 CD D3 1F CD 1B 21 DC 33 :D7
2118 20 18 E5 1A FE 23 28 02 :82
2120 B7 C9 13 1A 13 B7 C8 FE :3D
2128 21 CA 36 20 FE 4A CA 72 :C5
2130 21 FE 4C CA E1 21 FE 4B :80
2138 CA 38 22 FE 4E CA 71 22 :CD
2140 FE 4D CA 82 21 FE 57 CA :D7
2148 82 22 FE 53 28 08 FE 44 :67
2150 28 12 3E 0D 37 C9 1A CD :6C
2158 AA 22 13 FE 54 CA 43 22 :60
2160 1B C3 92 21 1A CD AA 22 :44
2168 13 FE 56 CA 5C 22 1B C3 :8D
2170 85 21 CD 94 22 CD B2 1F :C7
2178 3E 0D D8 EB 21 00 21 E3 :33
--------------------------------
SUM: 03 8E C1 71 A0 B6 E4 53 :50

2180 EB E9 C3 8E 1F CD 94 22 :C7
2188 CD 9A 22 32 5D 1F CD 06 :0A
2190 20 C9 CD 94 22 3E 01 CD :78
2198 A3 1F 1A FE 3A 20 3E 13 :85
21A0 CD B2 1F 38 38 22 70 1F :BF
21A8 22 6E 1F 13 CD B2 1F 38 :98
21B0 2C D5 ED 5B 70 1F B7 ED :7C
21B8 52 D1 38 21 23 22 72 1F :52
21C0 13 CD B2 1F 38 03 22 6E :7C
21C8 1F CD AF 1F D8 CD AC 1F :2A
21D0 D8 CD EB 1F 11 F3 2A CD :AA
21D8 E8 1F C3 EB 1F 3E 0D 37 :56
21E0 C9 3E 01 CD A3 1F 1A B7 :68
21E8 32 22 22 28 09 13 CD B2 :39
21F0 1F 38 EA 22 20 22 CD 09 :7B
21F8 20 D8 C4 23 22 20 F7 CD :E5
--------------------------------
SUM: 14 27 0F 9B 9E D4 08 3B :9A

2200 E2 1F 4C 6F 61 64 69 6E :58
2208 67 20 00 CD 9D 1F CD EB :C8
2210 1F 3A 22 22 B7 28 06 2A :AC
2218 20 22 22 70 1F C3 A6 1F :7B
2220 00 00 00 F5 CD E2 1F 46 :09
2228 6F 75 6E 64 20 20 20 00 :16
2230 CD 9D 1F CD EB 1F F1 C9 :1A
2238 CD 94 22 CD A3 1F D8 CD :B7
2240 15 20 C9 CD 94 22 CD A3 :F1
2248 1F 13 CD 94 22 1A FE 50 :1D
2250 CA 0C 20 FE 52 CA 0F 20 :3F
2258 3E 0D 37 C9 CD 94 22 1A :E8
2260 CD AA 22 CD 15 29 30 03 :D7
2268 3E 03 C9 32 5D 1F C3 27 :A2
```

**誌面50ページ・第2段**

```
2270 20 CD 94 22 CD A3 1F 1A :4C
2278 13 FE 3A CA 12 20 3E 0D :92
--------------------------------
SUM: 0B 05 E5 D4 75 53 36 FC :C3

2280 37 C9 3A 5C 1F FE 50 20 :23
2288 05 3E 28 C3 30 20 3E 50 :0C
2290 C3 30 20 13 1A FE 20 28 :86
2298 FA C9 CD 94 22 13 1A 1B :8E
22A0 FE 3A 28 03 C3 AD 25 1A :12
22A8 13 13 FE 61 D8 FE 7B D0 :A6
22B0 E6 DF C9 CD 75 25 3A 5D :8C
22B8 1F CD 51 28 D8 CA 06 29 :36
22C0 CD 91 25 30 01 C9 CD FF :49
22C8 26 D8 CD 6B 27 20 16 7E :11
22D0 CD 7C 25 D8 CD 84 25 D8 :94
22D8 E5 01 1E 00 09 7E E1 CD :39
22E0 4E 27 D8 18 06 CD A2 27 :01
22E8 3E 09 D8 ED 53 DF 27 22 :87
22F0 E1 27 CD 3F 29 CD 70 25 :9F
22F8 AF C9 CD 75 25 3A 5D 1F :95
--------------------------------
SUM: D0 FF 0E 4B 18 67 27 D2 :A0

2300 CD 51 28 D8 CA 03 29 CD :E1
2308 91 25 30 01 C9 CD 6B 27 :0F
2310 D8 3E 08 37 C0 E5 ED 5B :42
2318 74 1F 01 20 00 ED B0 E1 :32
2320 7E CD 84 25 D8 CD 2A 29 :EC
2328 CD 70 25 AF C9 3A 5D 1F :90
2330 CD 51 28 D8 CA 09 29 3A :54
2338 1E 29 B7 20 04 37 3E 0C :A3
2340 C9 CD 75 25 3A 5D 1F CD :B3
2348 91 25 D8 CD 5C 26 C9 3A :E0
2350 5D 1F CD 51 28 D8 CA 0C :70
2358 29 AF 32 67 1F 32 18 24 :FE
2360 3A 1E 29 B7 20 04 37 3E :D1
2368 0C C9 CD 75 25 3A 5D 1F :F2
2370 CD 91 25 D8 CD FF 26 D8 :25
2378 CD E3 25 C9 CD 75 25 3A :3F
--------------------------------
SUM: A0 A5 75 73 7E 28 C8 64 :FF

2380 5D 1F CD 51 28 D8 20 09 :C3
2388 CD B4 25 32 5D 1F C3 00 :17
2390 29 CD D0 1F FE 1B CA 0D :D5
2398 24 FE 0D 20 06 3A 18 24 :CB
23A0 B7 20 5F 3A 67 1F 4F 06 :4B
23A8 03 CB 3F 10 FC 2A 60 1F :C2
23B0 16 00 5F 19 EB 2A 64 1F :26
23B8 3E 01 CD 44 25 38 3D 79 :63
```

**誌面50ページ・第3段**

```
23C0 E6 07 06 05 87 10 FD 2A :B6
23C8 64 1F 85 6F 30 01 24 7E :4A
23D0 B7 28 13 FE FF 28 36 ED :3A
23D8 5B 74 1F 01 20 00 ED B0 :AC
23E0 CD EC 23 C3 25 23 CD EC :A0
23E8 23 30 A6 C9 21 67 1F 34 :9D
23F0 7E 21 66 1F BE 28 16 32 :52
23F8 18 24 B7 C9 F5 CD 0D 24 :AF
--------------------------------
SUM: 67 AD 3C 50 CB AF 68 B2 :34

2400 F1 C9 21 67 1F 7E B7 28 :BE
2408 01 35 AF 18 04 AF 32 67 :49
2410 1F 32 18 24 3E 08 37 C9 :D3
2418 00 3A 5D 1F CD 51 28 D8 :D4
2420 CA 0F 29 CD 91 25 D8 CD :2A
2428 FF 26 D8 3E 24 CD F4 1F :3F
2430 CD 21 27 CD C1 1F 11 99 :6C
2438 28 CD E5 1F 06 10 ED 5B :57
2440 60 1F 2A 64 1F 3E 01 CD :38
2448 44 25 D8 CD 54 24 C8 13 :61
2450 10 F0 AF C9 C5 D5 06 08 :20
2458 7E B7 28 0F FE FF 28 12 :A3
2460 CD E3 27 CD EE 1F CD C7 :45
2468 1F 72 24 11 20 00 19 10 :0F
2470 E7 3E AF D1 C1 B7 C9 3A :20
2478 5D 1F CD 9C 25 D8 CD 91 :40
--------------------------------
SUM: 31 2A F2 0D D4 8B 85 AC :EA

2480 25 D8 CD FF 26 D8 CD 6B :FF
2488 27 D8 3E 08 37 C0 7E CD :87
2490 7C 25 D8 36 00 E5 01 1E :B3
2498 00 09 7E E1 CD 4E 27 D8 :82
24A0 2A 64 1F 3E 01 CD 5A 25 :38
24A8 D4 10 27 C9 3A 5D 1F CD :57
24B0 9C 25 D8 CD 91 25 D8 D5 :C9
24B8 CD 6B 27 ED 53 DF 27 22 :C7
24C0 E1 27 D1 D8 3E 08 37 C0 :EE
24C8 7E CD 7C 25 D8 3A 5D 1F :7A
24D0 F5 CD A3 1F F1 32 5D 1F :23
24D8 CD 6B 27 D8 3E 0A 37 C8 :7E
24E0 ED 5B DF 27 2A 64 1F 3E :39
24E8 01 CD 44 25 D8 2A 74 1F :CC
24F0 23 ED 5B E1 27 13 01 11 :98
24F8 00 ED B0 ED 5B DF 27 2A :15
--------------------------------
SUM: 61 10 EB ED 12 F7 CE 75 :95

2500 64 1F 3E 01 CD 5A 25 C9 :D7
2508 3A 5D 1F CD 9C 25 D8 CD :E9
```

**誌面51ページ・第1段**

```
2510 91 25 D8 CD 6B 27 D8 3E :03
2518 08 37 C0 CB F6 2A 64 1F :6D
2520 3E 01 CD 5A 25 C9 3A 5D :EB
2528 1F CD 9C 25 D8 CD 91 25 :08
2530 D8 CD 6B 27 D8 3E 08 37 :8C
2538 C0 CB B6 2A 64 1F 3E 01 :2D
2540 CD 5A 25 C9 08 3A 5D 1F :D3
2548 CD 9C 25 D8 CD 91 25 D8 :C1
2550 D6 41 32 06 2B 08 CD 00 :4F
2558 2B C9 08 3A 5D 1F CD 9C :1B
2560 25 D8 CD 91 25 D8 D6 41 :6F
2568 32 06 2B 08 CD 03 2B C9 :2F
2570 F5 3E 01 18 02 F5 AF 32 :24
2578 1E 29 F1 C9 B7 CB 77 C8 :C2
--------------------------------
SUM: 31 83 ED 91 0B 50 8D 44 :5E

2580 3E 04 37 C9 E5 E6 87 21 :B5
2588 1F 29 BE E1 C8 3E 06 37 :2A
2590 C9 FE 41 38 04 FE 45 3F :C6
2598 D0 3E 0B C9 CD 51 28 D8 :00
25A0 CD 63 28 20 04 3E 03 37 :F4
25A8 C9 CD 91 25 C9 3A 20 29 :98
25B0 CD 63 28 C0 3A 7D 1F B7 :A5
25B8 20 02 3E 54 FE 01 20 02 :D5
25C0 3E 53 FE 03 20 02 3E 51 :43
25C8 C9 F5 32 20 29 FE 54 20 :AB
25D0 01 AF FE 53 20 02 3E 01 :62
25D8 FE 51 20 02 3E 03 32 7D :61
25E0 1F F1 C9 2A 74 1F 01 1E :B5
25E8 00 09 7E 32 DE 27 ED 4B :F6
25F0 72 1F 2A 70 1F E5 3A DE :47
25F8 27 2A 62 1F 5F 16 00 19 :60
--------------------------------
SUM: 37 89 81 67 FA AF 86 D7 :AE

2600 7E 32 DE 27 EB 29 29 29 :1B
2608 29 EB E1 B7 28 19 FE 80 :6B
2610 30 19 3E 10 CD 44 25 D8 :A5
2618 11 00 10 19 E5 69 60 B7 :9F
2620 ED 52 4D 44 E1 30 CE 3E :ED
2628 07 37 C9 D6 7F FE 11 30 :9B
2630 F6 3D 0B B8 20 F1 06 00 :0D
2638 03 B7 28 07 F5 CD 44 25 :14
2640 38 14 F1 D5 1E 00 57 19 :A0
2648 E3 5F 16 00 19 EB 2A 64 :EA
2650 1F 3E 01 CD 44 25 D1 D8 :3D
2658 ED B0 AF C9 ED 5B DF 27 :63
2660 2A E1 27 ED 4B 72 1F C5 :C0
2668 0B CB 38 CB 38 CB 38 CB :DF
2670 38 04 CD 21 27 B8 C1 3E :08
2678 09 D8 2A 74 1F E5 D5 C5 :1D
--------------------------------
SUM: 72 9C 63 98 6B 20 F3 DA :61

2680 11 18 00 19 5D 54 13 36 :3C
2688 00 01 07 00 ED B0 C1 D1 :37
2690 E1 3E 1E 85 6F 30 01 24 :86
2698 CD 36 27 77 2A 70 1F E5 :3F
26A0 2A 62 1F 5F 16 00 19 EB :24
26A8 29 29 29 29 EB 0B 78 03 :15
26B0 FE 10 38 21 36 80 CD 36 :20
26B8 27 77 E1 F5 3E 10 CD 5A :E9
```

**誌面51ページ・第2段**

```
26C0 25 38 10 11 00 10 19 E5 :8C
26C8 69 60 B7 ED 52 4D 44 E1 :31
26D0 F1 18 CC E1 C9 3C F5 C6 :76
26D8 7F 77 F1 E1 CD 5A 25 D8 :EC
26E0 CD 10 27 D8 2A 74 1F ED :86
26E8 5B E1 27 01 20 00 ED B0 :21
26F0 2A 64 1F ED 5B DF 27 3E :39
26F8 01 CD 5A 25 D8 AF C9 D5 :72
--------------------------------
SUM: 88 E8 F8 5E BD 34 92 A2 :EB

2700 E5 ED 5B 5E 1F 2A 62 1F :55
2708 3E 01 CD 44 25 E1 D1 C9 :F0
2710 D5 E5 ED 5B 5E 1F 2A 62 :0B
2718 1F 3E 01 CD 5A 25 E1 D1 :5C
2720 C9 C5 E5 06 80 0E 00 2A :31
2728 62 1F 7E B7 20 01 0C 23 :06
2730 10 F8 79 E1 C1 C9 C5 E5 :96
2738 06 80 2A 62 1F 7E B7 28 :8E
2740 06 23 10 F9 37 18 04 3E :C3
2748 80 90 B7 E1 C1 C9 D5 E5 :EC
2750 ED 5B 62 1F 6F 26 00 19 :77
2758 7E 36 00 FE 80 38 F5 E1 :40
2760 D1 FE 90 30 02 AF C9 3E :47
2768 07 37 C9 C5 0E 10 ED 5B :32
2770 60 1F 2A 64 1F 3E 01 CD :38
2778 44 25 38 24 06 08 7E FE :4F
--------------------------------
SUM: C5 2A 00 3E 98 E9 C9 F6 :6D

2780 FF 28 1A B7 28 0B D5 ED :ED
2788 5B 74 1F CD CD 27 D1 28 :A8
2790 0D D5 11 20 00 19 D1 10 :0D
2798 E5 13 0D 20 D5 3E AF B7 :9E
27A0 C1 C9 C5 0E 10 ED 5B 60 :15
27A8 1F 2A 64 1F 3E 01 CD 44 :1C
27B0 25 38 16 06 08 7E B7 28 :DE
27B8 11 FE FF 28 0D D5 11 20 :49
27C0 00 19 D1 10 F0 13 0D 20 :2A
27C8 E0 3E AF C1 C9 C5 D5 E5 :D6
27D0 06 10 13 23 1A BE 20 02 :46
27D8 10 F8 E1 D1 C1 C9 00 00 :44
27E0 00 00 00 C5 D5 E5 ED 5B :C7
27E8 74 1F 01 20 00 ED B0 CD :1E
27F0 27 28 3A 5D 1F CD F4 1F :E5
27F8 3E 3A CD F4 1F CD 9D 1F :E1
--------------------------------
SUM: 31 8D 11 1A D4 95 46 35 :CD

2800 CD 2A 29 ED 4B 72 1F 2A :13
2808 70 1F ED 5B 6E 1F CD 1E :4F
2810 28 09 2B CD 1E 28 EB CD :27
2818 1E 28 E1 D1 C1 C9 3E 3A :FA
2820 CD F4 1F CD BE 1F C9 F5 :48
2828 11 A9 28 CB 7F 28 03 3E :95
2830 08 11 E6 07 6F 26 00 29 :C4
2838 29 11 A9 28 19 EB CD E5 :C1
2840 1F F1 CB 77 3E 2A 20 02 :DC
2848 3E 20 CD F4 1F CD F1 1F :1B
2850 C9 CD 63 28 C8 FE 41 38 :60
2858 07 FE 4D 3F 38 02 B7 C9 :4B
2860 3E 03 C9 FE 54 C8 FE 53 :75
2868 C8 FE 51 C9 3D FE 0E 38 :61
```

**誌面51ページ・第3段**

```
2870 13 3C 11 E3 2A F5 CD E8 :17
2878 1F 3E 24 CD F4 1F F1 CD :1F
--------------------------------
SUM: F7 90 8F F6 69 AB 81 F2 :93

2880 C1 1F 18 0E 21 00 2A 87 :D8
2888 5F 16 00 19 5E 23 56 CD :32
2890 E8 1F CD C4 1F CD EB 1F :8E
2898 C9 20 43 6C 75 73 74 65 :59
28A0 72 73 20 46 72 65 65 0D :94
28A8 00 4E 75 6C 00 42 69 6E :48
28B0 00 42 61 73 00 3F 3F 3F :D3
28B8 00 41 73 63 00 3F 3F 3F :D4
28C0 00 3F 3F 3F 00 3F 3F 3F :7A
28C8 00 44 69 72 00 00 00 00 :1F
28D0 00 00 00 00 00 00 00 00 :00
28D8 00 00 00 00 00 00 00 00 :00
28E0 00 00 00 00 00 00 00 00 :00
28E8 00 00 00 00 00 00 00 00 :00
28F0 00 00 00 00 00 00 00 00 :00
28F8 00 00 00 00 00 00 00 00 :00
--------------------------------
SUM: 43 3B 39 90 85 C7 6A 10 :0D

2A00 1C 2A 2D 2A 3C 2A 50 2A :7D
2A08 60 2A 6B 2A 79 2A 8E 2A :7A
2A10 9D 2A A9 2A BD 2A CE 2A :79
2A18 DC 2A EA 2A 44 65 76 69 :A2
2A20 63 65 20 49 2F 4F 20 45 :14
2A28 72 72 6F 72 0D 44 65 76 :F1
2A30 69 63 65 20 4F 66 66 6C :D8
2A38 69 6E 65 0D 42 61 64 20 :70
2A40 46 69 6C 65 20 44 65 73 :BC
2A48 63 72 69 70 74 65 72 0D :06
2A50 57 72 69 74 65 20 50 72 :ED
2A58 6F 74 65 63 74 65 64 0D :F5
2A60 42 61 64 20 52 65 63 6F :B0
2A68 72 64 0D 42 61 64 20 46 :50
2A70 69 6C 65 20 4D 6F 64 65 :DF
2A78 0D 42 61 64 20 41 6C 6C :4D
--------------------------------
SUM: 35 84 5E 22 10 E4 4F B3 :2F

2A80 6F 63 61 74 69 6F 6E 20 :0D
2A88 54 61 62 6C 65 0D 46 69 :A4
2A90 6C 65 20 6E 6F 74 20 46 :A8
2A98 6F 75 6E 64 0D 44 65 76 :E2
2AA0 69 63 65 20 46 75 6C 6C :E4
2AA8 0D 46 69 6C 65 20 41 6C :5A
2AB0 72 65 61 64 79 20 45 78 :F2
2AB8 69 73 74 73 0D 52 65 73 :FA
2AC0 65 72 76 65 64 20 46 65 :E1
2AC8 61 74 75 72 65 0D 46 69 :DD
2AD0 6C 65 20 6E 6F 74 20 4F :B1
2AD8 70 65 6E 0D 53 79 6E 74 :FE
2AE0 61 78 20 45 72 72 6F 72 :03
2AE8 20 0D 42 61 64 20 44 61 :F9
2AF0 74 61 0D 43 6F 6D 70 6C :DD
2AF8 65 74 65 20 21 0D 00 00 :8C
--------------------------------
SUM: EB 29 41 70 6C 61 CD D8 :37
```

### リスト1-E　X1/X1turboディスクI/O

**誌面51ページ・第1段**

```
2B00 C3 07 2B C3 5E 2B 00 C5 :06
2B08 D5 E5 CD 11 2B E1 D1 C1 :36
2B10 C9 ED 73 D7 2C CD B8 2B :DC
2B18 CD DC 2B CD 0F 2C 3E 05 :1F
2B20 F5 E5 3E 80 CD 69 2C D5 :CF
2B28 11 FB F8 4B ED 78 4A ED :EB
2B30 78 0F 30 0B 0F 30 F8 4B :44
2B38 ED 78 77 23 4A 18 F0 E6 :37
2B40 4E D1 28 0B E1 F1 3D CA :2B
2B48 CA 2C CD 88 2C 18 D1 F1 :51
2B50 F1 08 3D CA 79 2C 08 CD :7A
2B58 A5 2C 30 C2 18 BD C5 D5 :32
2B60 E5 CD 68 2B E1 D1 C1 C9 :81
2B68 ED 73 D7 2C CD B8 2B CD :E0
2B70 DC 2B CD 0F 2C 3E 05 F5 :47
2B78 E5 3E A0 CD 69 2C D5 11 :0B
--------------------------------
SUM: DA F6 81 C3 B8 13 C6 A2 :47

2B80 FB F8 ED 78 0F 30 0B 0F :B1
2B88 30 F8 7E 4B ED 79 23 4A :C4
2B90 18 F0 CB 6F C2 C7 2C E6 :DD
2B98 7E D1 28 0D E1 F1 3D 20 :B3
2BA0 03 C3 CA 2C CD 88 2C 18 :55
2BA8 CE F1 F1 08 3D CA 79 2C :64
```

**誌面51ページ・第2段**

```
2BB0 08 CD A5 2C 30 BF 18 BA :67
2BB8 E5 6F 08 26 04 3E FF 2D :F0
2BC0 95 6F B7 ED 52 E1 DA C1 :76
2BC8 2C 7B 07 CB 12 07 CB 12 :6F
2BD0 07 CB 12 07 CB 12 7B E6 :29
2BD8 0F 3C 5F C9 E5 F3 CD 35 :4D
2BE0 2C 3A 06 2B E6 03 CB 3A :85
2BE8 30 02 F6 10 F6 80 32 06 :E6
2BF0 2B 0E FC ED 79 D5 1E 03 :91
2BF8 21 00 00 01 F8 0F ED 78 :8E
--------------------------------
SUM: FE DC ED 76 3E 04 48 33 :FA

2C00 E6 81 28 2E 2B 7C B5 20 :39
2C08 F5 1D 20 F2 C3 C4 2C 0E :E5
2C10 FB ED 51 E5 CD 5A 2C 7E :EF
2C18 0E F9 ED 79 72 E1 0E F8 :C6
2C20 3E 1E ED 79 E5 D5 06 20 :A2
2C28 10 FE 01 F8 0F ED 78 0F :8A
2C30 38 FB D1 E1 C9 D5 16 FF :98
2C38 01 FB 0F 3E A5 ED 79 3E :92
2C40 10 CD 53 2C ED 78 FE A5 :64
2C48 20 02 D1 C9 15 20 E9 D1 :AB
2C50 C3 C4 2C 3D 2A 34 12 20 :80
2C58 FA C9 21 D9 2C D5 3A 06 :FE
```

**誌面51ページ・第3段**

```
2C60 2B E6 0F 5F 16 00 19 D1 :7F
2C68 C9 FB 0E FA F3 ED 59 0E :13
2C70 F8 ED 79 3E 07 3D 20 FD :FD
2C78 C9 F5 01 FC 0F 3A 06 2B :35
--------------------------------
SUM: 0D B5 5C AC 06 04 F3 B3 :7A

2C80 E6 03 ED 79 F1 FB B7 C9 :BB
2C88 F5 E5 D5 CD 5A 2C 36 00 :38
2C90 AF 01 F9 0F ED 79 0D 3E :69
2C98 02 ED 79 CD 24 2C D1 CD :23
2CA0 0F 2C E1 F1 C9 1C 3E 10 :40
2CA8 BB D0 1E 01 E5 21 06 2B :E1
2CB0 7E EE 10 77 E6 10 20 02 :0B
2CB8 14 37 0E FC 7E ED 79 E1 :1A
2CC0 C9 3E 05 01 3E 02 01 3E :8C
2CC8 04 01 3E 01 CD 79 2C ED :A3
2CD0 7B D7 2C 37 C9 00 00 00 :7E
2CD8 00 00 00 00 00 00 00 00 :00
2CE0 00 00 00 00 00 00 00 00 :00
2CE8 00 00 00 00 00 00 00 00 :00
2CF0 00 00 00 00 00 00 00 00 :00
2CF8 00 00 00 00 00 00 00 00 :00
--------------------------------
SUM: 30 0D C0 C0 42 81 D5 1D :72
```