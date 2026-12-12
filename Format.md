[[Home]] > [[WAV 形式|Format]]

# WAV 形式

WAV (RIFF/WAVE) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_WAV で読みたい人は「レベル 3」から読んでください。
IO_WAV の使い方は [README](https://github.com/yoya/IO_WAV#readme) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | WAV を使ったことがある人 | WAV とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | fmt チャンクの 3 つの長さ、チャンネルマスク、形式タグの全一覧、チャンク ID と INFO の全一覧、cue・smpl・bext の中身、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、RF64・BW64 と ds64、落とし穴、安全、ffmpeg の癖、CVE、道具、うんちく |

例に使う `test.wav` は、ffmpeg で作った 440 Hz の正弦波 (8000 Hz、モノラル、16 ビット、0.005 秒) に、曲名 `hello` を付けた 172 バイトのファイルです。`ext.wav` は 6 チャンネル・24 ビットで作ったものです。`tests/data/` のファイルは、IO_WAV の [make.php](https://github.com/yoya/IO_WAV/blob/master/tests/data/make.php) が仕様から組み立てた合成データです。

# レベル 1: 入門

## WAV とは

WAV は、音のデータ (多くは圧縮していない PCM) を入れる形式です。
1991 年に IBM と Microsoft が出した "Multimedia Programming Interface and Data Specifications 1.0" で定められた RIFF というコンテナ形式の上に作られています。

RIFF の上の形式は WAV のほかにもあります。

| ファイル | RIFF の種類 |
|---|---|
| `.wav` | `WAVE` |
| `.avi` | `AVI ` |
| `.webp` | `WEBP` |
| `.sf2` (SoundFont) | `sfbk` |

## 全体の形

WAV ファイル全体が 1 つの RIFF チャンクで、その中に fmt チャンク (音の形式) や data チャンク (音そのもの) が並びます。

![WAV ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-overview.svg)

1. RIFF ヘッダ: `RIFF`、残りの大きさ、種類 `WAVE` の 12 バイト。
2. fmt チャンク: 形式 (PCM など)、チャンネル数、サンプリング周波数、ビット数。
3. data チャンク: サンプルの並び。ステレオなら左・右・左・右…と交互に入ります。
4. そのほか、曲名などを入れる LIST チャンクなどが入ることがあります。

# レベル 2: 基礎

## チャンクの見分け方

どのチャンクも「4 文字の ID」「4 バイトの大きさ」「中身」の順です。大きさには 8 バイトのヘッダを含みません。
大きさが奇数のときは、後ろに値 0 のパディングが 1 バイト入ります (パディングは大きさに含みません)。

| ID | 中身 |
|---|---|
| `RIFF` | ファイル全体。中身の先頭 4 バイトが種類 `WAVE` |
| `fmt ` (最後は空白) | 音の形式 |
| `data` | サンプル |
| `LIST` | 中身の先頭 4 バイトが種類。`INFO` なら曲名などの文字情報 |
| `fact` | 圧縮した形式でのサンプル数 |

チャンク ID の大文字・小文字には決まりがあります。RIFF 1.0 では、全部大文字の ID (`LIST`, `INFO`, `INAM`, `JUNK` など) は登録された全体共通の ID で、どの種類の RIFF でも同じ意味です。小文字の ID (`fmt `, `data`, `fact` など) は、その種類 (ここでは `WAVE`) の中だけで意味を持ちます。4 文字に満たない ID は右を空白 (0x20) で埋めるので、`fmt` は `fmt ` になります。

## 数はリトルエンディアン

2 バイトや 4 バイトの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `40 1f 00 00` は 0x00001f40 = 8000 です。

## 実際のバイト列

`test.wav` を `xxd` で見ると、こうなっています。

```
00000000: 5249 4646 a400 0000 5741 5645 666d 7420  RIFF....WAVEfmt 
00000010: 1000 0000 0100 0100 401f 0000 803e 0000  ........@....>..
00000020: 0200 1000 4c49 5354 2800 0000 494e 464f  ....LIST(...INFO
00000030: 494e 414d 0600 0000 6865 6c6c 6f00 4953  INAM....hello.IS
00000040: 4654 0d00 0000 4c61 7666 3633 2e31 2e31  FT....Lavf63.1.1
00000050: 3032 0000 6461 7461 5000 0000 0000 6b05  02..dataP.....k.
00000060: 320a c50d b60f cd0f 050e 940a e405 8100  2...............
(以下略)
```

- 0 バイト目の `RIFF` の後の `a4 00 00 00` (164) は、ファイル全体 (172) から最初の 8 バイトを引いた大きさです。
- 12 バイト目から fmt チャンク (大きさ 16)、36 バイト目から LIST チャンク (大きさ 40)、84 バイト目から data チャンク (大きさ 80) です。
- LIST の中の `ISFT` は大きさが 13 (奇数) なので、83 バイト目にパディングの `00` が 1 つ入っています。
- data の中身 `00 00`, `6b 05`, `32 0a` … が、16 ビットのサンプル 0, 1387, 2610 … です。

## IO_WAV で見る

`sample/wavdump.php` は、チャンクの並びと fmt チャンクの中身を表示します。

```
% php sample/wavdump.php -f test.wav
RIFF container Length:164
WAVE Chunks(count:3)
Chunk[0] ID:fmt  Size:16
    FormatTag:1(PCM) Channels:1 SamplesPerSec:8000
    AvgBytesPerSec:16000 BlockAlign:2 BitsPerSample:16
Chunk[1] ID:LIST Size:40
    Data(size:40)
Chunk[2] ID:data Size:80
    Data(size:80)
```

`parse()` の結果の `_wavChunks` の各要素は、`ChunkID`, `ChunkSize`, `_chunkOffset` (チャンクの位置。上の例では 12, 36, 84) と、チャンクごとの値を持ちます。

# レベル 3: 詳細

## fmt チャンク (PCM)

![fmt チャンクのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-fmt.svg)

| 位置 (中身の先頭から) | 大きさ | 内容 | Windows の構造体のメンバ | IO_WAV のキー |
|---|---|---|---|---|
| 0 | 2 | 形式タグ (下の表) | `wFormatTag` | `FormatTag` |
| 2 | 2 | チャンネル数 | `nChannels` | `Channels` |
| 4 | 4 | サンプリング周波数 (Hz) | `nSamplesPerSec` | `SamplesPerSec` |
| 8 | 4 | 1 秒あたりのバイト数 | `nAvgBytesPerSec` | `AvgBytesPerSec` |
| 12 | 2 | ブロックの大きさ (全チャンネル分の 1 サンプルのバイト数) | `nBlockAlign` | `BlockAlign` |
| 14 | 2 | 1 サンプルのビット数 | `wBitsPerSample` | `BitsPerSample` |

PCM では、ブロックの大きさ = チャンネル数 × ビット数 ÷ 8、1 秒あたりのバイト数 = 周波数 × ブロックの大きさ になります。

## fmt チャンクの 3 つの長さ

fmt チャンクの中身は、形式によって長さが変わります。

![fmt チャンクの 3 つの長さ](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-extensible.svg)

| 長さ | 構造体 | 追加されるもの | IO_WAV のキー |
|---|---|---|---|
| 16 | PCMWAVEFORMAT | (上の表のとおり) | |
| 18 以上 | WAVEFORMATEX | 位置 16 に 2 バイトの `cbSize` (この後に続く追加情報の長さ) | `cbSize` |
| 40 | WAVEFORMATEXTENSIBLE | 位置 18 に有効ビット数 (2)、20 にチャンネルマスク (4)、24 に SubFormat の GUID (16) | `ValidBitsPerSample`, `ChannelMask`, `SubFormat` |

WAVEFORMATEXTENSIBLE は、3 チャンネル以上や 16 ビットを超えるサンプルのための形です。形式タグを 0xFFFE にし、本当の形式は SubFormat の GUID で表します。

- 有効ビット数: ビット数 (コンテナの大きさ、8 の倍数) のうち、実際に使うビット数。20 ビットの音を 24 ビットのコンテナに入れるなら 20 です。
- チャンネルマスク: どのチャンネルがどのスピーカーかを表すビット。0x1 が前左、0x2 が前右、0x4 が前中央、0x8 が低音 (LFE)、0x10 が後左、0x20 が後右…で、data の中のチャンネルはビットの低い順に並びます。`ext.wav` の 0x3f は 5.1ch です。
- SubFormat: PCM なら `00000001-0000-0010-8000-00aa00389b71`。最初の 3 つの区切りはリトルエンディアンで入るので、ファイルのバイト列は `01 00 00 00 00 00 10 00 80 00 00 aa 00 38 9b 71` です。IO_WAV はバイト列のまま持ちます。

```
% php sample/wavdump.php -f ext.wav
RIFF container Length:924
WAVE Chunks(count:2)
Chunk[0] ID:fmt  Size:40
    FormatTag:65534(EXTENSIBLE) Channels:6 SamplesPerSec:48000
    AvgBytesPerSec:864000 BlockAlign:18 BitsPerSample:24
    cbSize:22
    ValidBitsPerSample:24 ChannelMask:63
    SubFormat:0100 0000 0000 1000 8000 00aa 0038 9b71 
Chunk[1] ID:data Size:864
    Data(size:864)
```

### WAVEFORMATEXTENSIBLE の決まり

Microsoft の "Multiple channel audio data and WAVE files" が決めている値の関係です。

| フィールド | 決まり |
|---|---|
| `cbSize` | 22 以上 (Samples の 2 + `dwChannelMask` の 4 + SubFormat の 16)。fmt の中身は 40 バイト以上になる |
| `wBitsPerSample` | コンテナの大きさ。8 の倍数でなければならない。可変ビットレートの形式では 0 |
| 位置 18 の 2 バイト | 共用体 (union) `Samples`。`wValidBitsPerSample` (有効ビット数)、`wSamplesPerBlock` (`wBitsPerSample` が 0 のとき、圧縮ブロックあたりのサンプル数。0 なら可変)、`wReserved` (どちらでもなければ 0) のどれか |
| `wValidBitsPerSample` | `wBitsPerSample` を超えたら形式ごと拒否する。有効なビットは上位に寄せ (MSB 詰め)、残りの下位ビットは 0 |
| `nBlockAlign` | PCM と浮動小数点では `nChannels × wBitsPerSample ÷ 8` |
| `nAvgBytesPerSec` | `nBlockAlign × nSamplesPerSec`。有効ビット数ではなくコンテナの大きさで数える |

この文書は、`nChannels = 2; wBitsPerSample = 20; nBlockAlign = 5` のような組み合わせを新しい形式では明示的に禁じています。WAVE_FORMAT_PCM の側では、`wBitsPerSample` をコンテナの大きさとみなすソフトと有効ビット数とみなすソフトが混在していて、Microsoft はこの曖昧さを PCM については解決しないと書いています。

### チャンネルマスクのビット

![dwChannelMask のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-channelmask.svg)

| ビット | 値 | 定数 (`SPEAKER_` の後) | 位置 |
|---|---|---|---|
| 0 | 0x1 | `FRONT_LEFT` | 前左 (FL) |
| 1 | 0x2 | `FRONT_RIGHT` | 前右 (FR) |
| 2 | 0x4 | `FRONT_CENTER` | 前中央 (FC) |
| 3 | 0x8 | `LOW_FREQUENCY` | 低音 (LF、LFE) |
| 4 | 0x10 | `BACK_LEFT` | 後左 (BL) |
| 5 | 0x20 | `BACK_RIGHT` | 後右 (BR) |
| 6 | 0x40 | `FRONT_LEFT_OF_CENTER` | 前中央の左 (FLC) |
| 7 | 0x80 | `FRONT_RIGHT_OF_CENTER` | 前中央の右 (FRC) |
| 8 | 0x100 | `BACK_CENTER` | 後中央 (BC) |
| 9 | 0x200 | `SIDE_LEFT` | 横左 (SL) |
| 10 | 0x400 | `SIDE_RIGHT` | 横右 (SR) |
| 11 | 0x800 | `TOP_CENTER` | 天井中央 (TC) |
| 12 | 0x1000 | `TOP_FRONT_LEFT` | 上前左 (TFL) |
| 13 | 0x2000 | `TOP_FRONT_CENTER` | 上前中央 (TFC) |
| 14 | 0x4000 | `TOP_FRONT_RIGHT` | 上前右 (TFR) |
| 15 | 0x8000 | `TOP_BACK_LEFT` | 上後左 (TBL) |
| 16 | 0x10000 | `TOP_BACK_CENTER` | 上後中央 (TBC) |
| 17 | 0x20000 | `TOP_BACK_RIGHT` | 上後右 (TBR) |
| 18〜30 | 0x40000〜0x40000000 | (予約) | 定義なし。この並びより後のチャンネルの順序は決まっていない |
| 31 | 0x80000000 | `RESERVED` | 位置ではない。最上位ビットが立った値 (0xFFFFFFFF など) は「どの配置にも対応する」という能力の表明 |

- data の中のチャンネルは、マスクで立っているビットの低い順に並びます。前左・前右・低音を含むストリームなら、チャンネル 1 が前左、2 が前右、3 が低音です。
- マスクが 0 なら、どのスピーカーにも割り当てず、チャンネル 1 を出力ポート 1 へ、2 を 2 へ、と順に送ります。
- `nChannels` が立っているビットの数より少なければ、上位の余ったビットは無視します。多ければ、残りのチャンネルは位置なしになります (避けるよう勧められています)。
- `tests/data/extensible.wav` のマスクは 3 (前左 + 前右)、`ext.wav` の 0x3f は前左・前右・前中央・低音・後左・後右の 5.1ch です。

## 形式タグ

IO_WAV の `getFormatName()` が名前を知っている値です。

| 値 | 名前 | 内容 |
|---|---|---|
| 0x0001 | PCM | 整数の PCM (いちばん多い) |
| 0x0002 | ADPCM | Microsoft ADPCM |
| 0x0003 | IEEE_FLOAT | 浮動小数点の PCM |
| 0x0006 | ALAW | A-law |
| 0x0007 | MULAW | μ-law |
| 0x0009 | DRM | |
| 0x0055 | MPEGLAYER3 | MP3 |
| 0x5346 | SWF_ADPCM | Adobe SWF の ADPCM |
| 0xFFFE | EXTENSIBLE | 本当の形式は SubFormat にある |

`0x5346` (SWF_ADPCM) は、下の Microsoft の一覧にも RFC 2361 にも無い値で、IO_WAV が独自に名前を付けているものです。

### Microsoft ADPCM の fmt

形式タグ 2 の fmt は、WAVEFORMATEX の後に `wSamplesPerBlock` (2)、`wNumCoef` (2)、係数の組 `aCoef` (4 × `wNumCoef`) が続きます。1994 年の改訂 (Revision 3.0) の決まりは次のとおりです。

- `wBitsPerSample` は 4 だけが定義されています。
- 1 ブロックのサンプル数は `((nBlockAlign - 7 × nChannels) × 8) ÷ (wBitsPerSample × nChannels) + 2` です。
- 係数は 8.8 の符号付き固定小数点で、次の 7 組を必ずこの順に入れます。使わない組があっても 7 組すべて入れ、エンコーダが足す組はその後ろに続けます。標準の 7 組なら `cbSize` は 32 です。

| 組 | Coef1 | Coef2 |
|---|---|---|
| 0 | 256 | 0 |
| 1 | 512 | -256 |
| 2 | 0 | 0 |
| 3 | 192 | 64 |
| 4 | 240 | 0 |
| 5 | 460 | -208 |
| 6 | 392 | -232 |

`tests/data/adpcm.wav` (8000 Hz、モノラル、`nBlockAlign` 256) では `(256 - 7) × 8 ÷ 4 + 2 = 500` で、`SamplesPerBlock` が 500 になっています。

```
% php sample/wavdump.php -f tests/data/adpcm.wav
RIFF container Length:338
WAVE Chunks(count:3)
Chunk[0] ID:fmt  Size:50
    FormatTag:2(ADPCM) Channels:1 SamplesPerSec:8000
    AvgBytesPerSec:4096 BlockAlign:256 BitsPerSample:4
    cbSize:32
    SamplesPerBlock:500 NumCoef:7
Chunk[1] ID:fact Size:4
    Data(size:4)
Chunk[2] ID:data Size:256
    Data(size:256)
% xxd -s 12 -l 58 tests/data/adpcm.wav
0000000c: 666d 7420 3200 0000 0200 0100 401f 0000  fmt 2.......@...
0000001c: 0010 0000 0001 0400 2000 f401 0700 0001  ........ .......
0000002c: 0000 0002 00ff 0000 0000 c000 4000 f000  ............@...
0000003c: 0000 cc01 30ff 8801 18ff                 ....0.....
```

ファイル先頭から 42 バイト目 (0x2a) の `00 01 00 00` が組 0 の (256, 0)、続く `00 02 00 ff` が組 1 の (512, -256) です。IO_WAV は `SamplesPerBlock` と `NumCoef` までを読み、係数は読みません。

### 登録されている形式タグの全一覧

Windows SDK の `mmreg.h` (Windows Kits 10.0.15063 の版、McGill 大学の抜粋) にある `WAVE_FORMAT_` の値を全部並べたものです。名前は `WAVE_FORMAT_` を省いています。† は RFC 2361 (1998 年 6 月) の一覧にも載っている値です。PCM (0x0001) は RIFF 1.0 と RFC 2361 から足しました。

| 値 | 名前 | 値 | 名前 | 値 | 名前 |
|---|---|---|---|---|---|
| `0x0000` | UNKNOWN† | `0x008C` | CONVEDIA_G729 | `0x1003` | OLISBC† |
| `0x0001` | PCM† | `0x008D` | CONGRUENCY | `0x1004` | OLIOPR† |
| `0x0002` | ADPCM† | `0x0091` | SBC24† | `0x1100` | LH_CODEC† |
| `0x0003` | IEEE_FLOAT† | `0x0092` | DOLBY_AC3_SPDIF† | `0x1101` | LH_CODEC_CELP |
| `0x0004` | VSELP† | `0x0093` | MEDIASONIC_G723 | `0x1102` | LH_CODEC_SBC8 |
| `0x0005` | IBM_CVSD† | `0x0094` | PROSODY_8KBPS | `0x1103` | LH_CODEC_SBC12 |
| `0x0006` | ALAW† | `0x0097` | ZYXEL_ADPCM† | `0x1104` | LH_CODEC_SBC16 |
| `0x0007` | MULAW† | `0x0098` | PHILIPS_LPCBB† | `0x1400` | NORRIS† |
| `0x0008` | DTS | `0x0099` | PACKED† | `0x1401` | ISIAUDIO_2† |
| `0x0009` | DRM | `0x00A0` | MALDEN_PHONYTALK | `0x1500` | SOUNDSPACE_MUSICOMPRESS† |
| `0x000A` | WMAVOICE9 | `0x00A1` | RACAL_RECORDER_GSM | `0x1600` | MPEG_ADTS_AAC |
| `0x000B` | WMAVOICE10 | `0x00A2` | RACAL_RECORDER_G720_A | `0x1601` | MPEG_RAW_AAC |
| `0x0010` | OKI_ADPCM† | `0x00A3` | RACAL_RECORDER_G723_1 | `0x1602` | MPEG_LOAS |
| `0x0011` | DVI_ADPCM† | `0x00A4` | RACAL_RECORDER_TETRA_ACELP | `0x1608` | NOKIA_MPEG_ADTS_AAC |
| `0x0012` | MEDIASPACE_ADPCM† | `0x00B0` | NEC_AAC | `0x1609` | NOKIA_MPEG_RAW_AAC |
| `0x0013` | SIERRA_ADPCM† | `0x00FF` | RAW_AAC1 | `0x160A` | VODAFONE_MPEG_ADTS_AAC |
| `0x0014` | G723_ADPCM† | `0x0100` | RHETOREX_ADPCM† | `0x160B` | VODAFONE_MPEG_RAW_AAC |
| `0x0015` | DIGISTD† | `0x0101` | IRAT† | `0x1610` | MPEG_HEAAC |
| `0x0016` | DIGIFIX† | `0x0111` | VIVO_G723† | `0x181C` | VOXWARE_RT24_SPEECH |
| `0x0017` | DIALOGIC_OKI_ADPCM† | `0x0112` | VIVO_SIREN† | `0x1971` | SONICFOUNDRY_LOSSLESS |
| `0x0018` | MEDIAVISION_ADPCM† | `0x0120` | PHILIPS_CELP | `0x1979` | INNINGS_TELECOM_ADPCM |
| `0x0019` | CU_CODEC† | `0x0121` | PHILIPS_GRUNDIG | `0x1C07` | LUCENT_SX8300P |
| `0x001A` | HP_DYN_VOICE | `0x0123` | DIGITAL_G723† | `0x1C0C` | LUCENT_SX5363S |
| `0x0020` | YAMAHA_ADPCM† | `0x0125` | SANYO_LD_ADPCM | `0x1F03` | CUSEEME |
| `0x0021` | SONARC† | `0x0130` | SIPROLAB_ACEPLNET | `0x1FC4` | NTCSOFT_ALF2CM_ACM |
| `0x0022` | DSPGROUP_TRUESPEECH† | `0x0131` | SIPROLAB_ACELP4800 | `0x2000` | DVM† |
| `0x0023` | ECHOSC1† | `0x0132` | SIPROLAB_ACELP8V3 | `0x2001` | DTS2 |
| `0x0024` | AUDIOFILE_AF36† | `0x0133` | SIPROLAB_G729 | `0x3313` | MAKEAVIS |
| `0x0025` | APTX† | `0x0134` | SIPROLAB_G729A | `0x4143` | DIVIO_MPEG4_AAC |
| `0x0026` | AUDIOFILE_AF10† | `0x0135` | SIPROLAB_KELVIN | `0x4201` | NOKIA_ADAPTIVE_MULTIRATE |
| `0x0027` | PROSODY_1612† | `0x0136` | VOICEAGE_AMR | `0x4243` | DIVIO_G726 |
| `0x0028` | LRC† | `0x0140` | G726ADPCM | `0x434C` | LEAD_SPEECH |
| `0x0030` | DOLBY_AC2† | `0x0141` | DICTAPHONE_CELP68 | `0x564C` | LEAD_VORBIS |
| `0x0031` | GSM610† | `0x0142` | DICTAPHONE_CELP54 | `0x5756` | WAVPACK_AUDIO |
| `0x0032` | MSNAUDIO† | `0x0150` | QUALCOMM_PUREVOICE | `0x674F` | OGG_VORBIS_MODE_1 |
| `0x0033` | ANTEX_ADPCME† | `0x0151` | QUALCOMM_HALFRATE | `0x6750` | OGG_VORBIS_MODE_2 |
| `0x0034` | CONTROL_RES_VQLPC† | `0x0155` | TUBGSM | `0x6751` | OGG_VORBIS_MODE_3 |
| `0x0035` | DIGIREAL† | `0x0160` | MSAUDIO1 | `0x676F` | OGG_VORBIS_MODE_1_PLUS |
| `0x0036` | DIGIADPCM† | `0x0161` | WMAUDIO2 | `0x6770` | OGG_VORBIS_MODE_2_PLUS |
| `0x0037` | CONTROL_RES_CR10† | `0x0162` | WMAUDIO3 | `0x6771` | OGG_VORBIS_MODE_3_PLUS |
| `0x0038` | NMS_VBXADPCM† | `0x0163` | WMAUDIO_LOSSLESS | `0x6C61` | ALAC |
| `0x0039` | CS_IMAADPCM† | `0x0164` | WMASPDIF | `0x7000` | 3COM_NBX |
| `0x003A` | ECHOSC3† | `0x0170` | UNISYS_NAP_ADPCM | `0x704F` | OPUS |
| `0x003B` | ROCKWELL_ADPCM† | `0x0171` | UNISYS_NAP_ULAW | `0x706D` | FAAD_AAC |
| `0x003C` | ROCKWELL_DIGITALK† | `0x0172` | UNISYS_NAP_ALAW | `0x7361` | AMR_NB |
| `0x003D` | XEBEC† | `0x0173` | UNISYS_NAP_16K | `0x7362` | AMR_WB |
| `0x0040` | G721_ADPCM† | `0x0174` | SYCOM_ACM_SYC008 | `0x7363` | AMR_WP |
| `0x0041` | G728_CELP† | `0x0175` | SYCOM_ACM_SYC701_G726L | `0x7A21` | GSM_AMR_CBR |
| `0x0042` | MSG723† | `0x0176` | SYCOM_ACM_SYC701_CELP54 | `0x7A22` | GSM_AMR_VBR_SID |
| `0x0043` | INTEL_G723_1 | `0x0177` | SYCOM_ACM_SYC701_CELP68 | `0xA100` | COMVERSE_INFOSYS_G723_1 |
| `0x0044` | INTEL_G729 | `0x0178` | KNOWLEDGE_ADVENTURE_ADPCM | `0xA101` | COMVERSE_INFOSYS_AVQSBC |
| `0x0045` | SHARP_G726 | `0x0180` | FRAUNHOFER_IIS_MPEG2_AAC | `0xA102` | COMVERSE_INFOSYS_SBC |
| `0x0050` | MPEG† | `0x0190` | DTS_DS | `0xA103` | SYMBOL_G729_A |
| `0x0052` | RT24† | `0x0200` | CREATIVE_ADPCM† | `0xA104` | VOICEAGE_AMR_WB |
| `0x0053` | PAC† | `0x0202` | CREATIVE_FASTSPEECH8† | `0xA105` | INGENIENT_G726 |
| `0x0055` | MPEGLAYER3† | `0x0203` | CREATIVE_FASTSPEECH10† | `0xA106` | MPEG4_AAC |
| `0x0059` | LUCENT_G723† | `0x0210` | UHER_ADPCM | `0xA107` | ENCORE_G726 |
| `0x0060` | CIRRUS† | `0x0215` | ULEAD_DV_AUDIO | `0xA108` | ZOLL_ASAO |
| `0x0061` | ESPCM† | `0x0216` | ULEAD_DV_AUDIO_1 | `0xA109` | SPEEX_VOICE |
| `0x0062` | VOXWARE† | `0x0220` | QUARTERDECK† | `0xA10A` | VIANIX_MASC |
| `0x0063` | CANOPUS_ATRAC† | `0x0230` | ILINK_VC | `0xA10B` | WM9_SPECTRUM_ANALYZER |
| `0x0064` | G726_ADPCM† | `0x0240` | RAW_SPORT | `0xA10C` | WMF_SPECTRUM_ANAYZER |
| `0x0065` | G722_ADPCM† | `0x0241` | ESST_AC3 | `0xA10D` | GSM_610 |
| `0x0066` | DSAT† | `0x0249` | GENERIC_PASSTHRU | `0xA10E` | GSM_620 |
| `0x0067` | DSAT_DISPLAY† | `0x0250` | IPI_HSX | `0xA10F` | GSM_660 |
| `0x0069` | VOXWARE_BYTE_ALIGNED† | `0x0251` | IPI_RPELP | `0xA110` | GSM_690 |
| `0x0070` | VOXWARE_AC8† | `0x0260` | CS2 | `0xA111` | GSM_ADAPTIVE_MULTIRATE_WB |
| `0x0071` | VOXWARE_AC10† | `0x0270` | SONY_SCX | `0xA112` | POLYCOM_G722 |
| `0x0072` | VOXWARE_AC16† | `0x0271` | SONY_SCY | `0xA113` | POLYCOM_G728 |
| `0x0073` | VOXWARE_AC20† | `0x0272` | SONY_ATRAC3 | `0xA114` | POLYCOM_G729_A |
| `0x0074` | VOXWARE_RT24† | `0x0273` | SONY_SPC | `0xA115` | POLYCOM_SIREN |
| `0x0075` | VOXWARE_RT29† | `0x0280` | TELUM_AUDIO | `0xA116` | GLOBAL_IP_ILBC |
| `0x0076` | VOXWARE_RT29HW† | `0x0281` | TELUM_IA_AUDIO | `0xA117` | RADIOTIME_TIME_SHIFT_RADIO |
| `0x0077` | VOXWARE_VR12† | `0x0285` | NORCOM_VOICE_SYSTEMS_ADPCM | `0xA118` | NICE_ACA |
| `0x0078` | VOXWARE_VR18† | `0x0300` | FM_TOWNS_SND† | `0xA119` | NICE_ADPCM |
| `0x0079` | VOXWARE_TQ40† | `0x0350` | MICRONAS | `0xA11A` | VOCORD_G721 |
| `0x007A` | VOXWARE_SC3 | `0x0351` | MICRONAS_CELP833 | `0xA11B` | VOCORD_G726 |
| `0x007B` | VOXWARE_SC3_1 | `0x0400` | BTV_DIGITAL† | `0xA11C` | VOCORD_G722_1 |
| `0x0080` | SOFTSOUND† | `0x0401` | INTEL_MUSIC_CODER | `0xA11D` | VOCORD_G728 |
| `0x0081` | VOXWARE_TQ60† | `0x0402` | INDEO_AUDIO | `0xA11E` | VOCORD_G729 |
| `0x0082` | MSRT24† | `0x0450` | QDESIGN_MUSIC | `0xA11F` | VOCORD_G729_A |
| `0x0083` | G729A† | `0x0500` | ON2_VP7_AUDIO | `0xA120` | VOCORD_G723_1 |
| `0x0084` | MVI_MVI2† | `0x0501` | ON2_VP6_AUDIO | `0xA121` | VOCORD_LBC |
| `0x0085` | DF_G726† | `0x0680` | VME_VMPCM† | `0xA122` | NICE_G728 |
| `0x0086` | DF_GSM610† | `0x0681` | TPC | `0xA123` | FRACE_TELECOM_G729 |
| `0x0088` | ISIAUDIO† | `0x08AE` | LIGHTWAVE_LOSSLESS | `0xA124` | CODIAN |
| `0x0089` | ONLIVE† | `0x1000` | OLIGSM† | `0xF1AC` | FLAC |
| `0x008A` | MULTITUDE_FT_SX20 | `0x1001` | OLIADPCM† | `0xFFFE` | EXTENSIBLE |
| `0x008B` | INFOCOM_ITS_G721_ADPCM | `0x1002` | OLICELP† | `0xFFFF` | DEVELOPMENT |

この一覧について、知っておくとよいことです。

- 0x0000 (UNKNOWN) は未知の形式、0xFFFE (EXTENSIBLE) は SubFormat の GUID を見よという印、0xFFFF (DEVELOPMENT) は開発中の形式に一時的に使う値です。`mmreg.h` は、出荷前には正式な値を Microsoft から取るよう求め、新しい形式はなるべく WAVEFORMATEXTENSIBLE と独自 GUID で作るよう勧めています。
- `IMA_ADPCM` は独自の値を持たず、`DVI_ADPCM` (0x0011) の別名です。
- RFC 2361 と `mmreg.h` で名前が違う値があります。0x0039 は RFC では Roland の `ROLAND_RDAC`、`mmreg.h` では Crystal Semiconductor の `CS_IMAADPCM` です。0x0084 は `MVI_MV12` と `MVI_MVI2`、0x1401 は RFC では 0x0088 と同じ `ISIAUDIO` で、`mmreg.h` では `ISIAUDIO_2` に直っています。
- RIFF 1.0 (1991 年) は、0x0101〜0x0103 を IBM の mu-law、A-law、AVC ADPCM (`IBM_FORMAT_MULAW` など) としていました。RFC 2361 と `mmreg.h` では 0x0101 は BeCubed Software の `IRAT` です。
- RFC 2361 は、MIME の引数で形式タグを `audio/vnd.wave;codec=YYY` と書く方法も決めています。YYY は 16 進で、PCM なら `codec=1`、0x0011 なら `codec=11` です。

## サンプルの並び

data チャンクのサンプルは、ブロック (全チャンネルの 1 サンプル分) ごとに、チャンネル 1、チャンネル 2… の順に並びます。
8 ビットの PCM は符号なし (無音が 128)、9 ビット以上は符号付き (無音が 0) です。

## LIST チャンクと fact チャンク

LIST チャンクの中身は、4 文字の種類の後に、小さなチャンクが並んだものです。種類が `INFO` なら、文字情報が入ります。文字列は 0 で終わります。

| ID | 内容 | 定義 |
|---|---|---|
| `IARL` | 原本の保管場所 | RIFF 1.0 |
| `IART` | 作者 (原作のアーティスト) | RIFF 1.0 |
| `ICMS` | 制作を依頼した人・組織 | RIFF 1.0 |
| `ICMT` | コメント。改行文字は入れない | RIFF 1.0 |
| `ICOP` | 著作権。複数あるときは `; ` で区切る | RIFF 1.0 |
| `ICRD` | 作成日。`1553-05-03` のように年-月-日、月日は 2 桁 | RIFF 1.0 |
| `ICRP` | 画像の切り抜きの有無・方法 | RIFF 1.0 |
| `IDIM` | 原本の寸法 | RIFF 1.0 |
| `IDPI` | 取り込んだ装置の DPI | RIFF 1.0 |
| `IENG` | エンジニア。複数は `; ` で区切る | RIFF 1.0 |
| `IGNR` | ジャンル | RIFF 1.0 |
| `IKEY` | キーワード。`; ` で区切る | RIFF 1.0 |
| `ILGT` | 取り込み時の明るさの設定 | RIFF 1.0 |
| `IMED` | 原本の媒体 | RIFF 1.0 |
| `INAM` | 題名 (曲名) | RIFF 1.0 |
| `IPLT` | 取り込み時の色数 | RIFF 1.0 |
| `IPRD` | 元々入れる予定だった製品名 | RIFF 1.0 |
| `ISBJ` | 内容の説明 | RIFF 1.0 |
| `ISFT` | 作ったソフト | RIFF 1.0 |
| `ISHP` | 取り込み時のシャープネスの設定 | RIFF 1.0 |
| `ISRC` | 原本を提供した人・組織 | RIFF 1.0 |
| `ISRF` | 原本の形 (スライド、紙など) | RIFF 1.0 |
| `ITCH` | 取り込んだ技術者 | RIFF 1.0 |
| `ISMP` | 取り込み開始点の SMPTE タイムコード `HH:MM:SS:FF` | `mmreg.h` (1993 年 8 月 30 日の追加) |
| `IDIT` | 取り込みを始めた日時。`ctime()` 形式の 26 文字 (`"Wed Jan 02 02:03:55 1990\n\0"`) | `mmreg.h` (1993 年 8 月 30 日の追加) |
| `ITRK` | トラック番号 (1 から) | `mmreg.h` |
| `ITOC` | 元の CD の目次 | `mmreg.h` |

RIFF 1.0 の INFO はどの種類の RIFF にも共通なので、画像向けの ID (`IDPI`, `ICRP` など) も含まれています。どれも 0 で終わる文字列 (ZSTR) です。仕様は、知らない ID は無視するよう求めています。文字コードは、`CSET` チャンクが無いか、その `wCodePage` が 0 なら ISO 8859/1 とみなす決まりです。

fact チャンクは、圧縮した形式 (PCM 以外) で、サンプル数 (4 バイト) を入れます。

IO_WAV は、どちらも中身をバイト列 (`Data`) のまま持ちます。

## チャンク ID の全一覧

WAVE の中に現れるチャンクを、定義した文書ごとに並べます。IO_WAV は `fmt ` 以外のチャンクをすべて `Data` (バイト列) のまま持ち、先頭が `RIFF` / `WAVE` 以外のものは読めません。

![WAVE のチャンク ID の分類](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-chunk-map.svg)

| ID | 定義 | 中身 | 数・位置 | IO_WAV |
|---|---|---|---|---|
| `RIFF` | RIFF 1.0 | ファイル全体。大きさ 4 バイト、種類 `WAVE`、チャンクの列 | 先頭に 1 つ | 読む |
| `RIFX` | RIFF 1.0 | 整数がビッグエンディアンの RIFF。1.0 の時点で定義された種類は無い | 先頭 | 未対応 (例外) |
| `RF64` | EBU Tech 3306 | 4 GiB を超える WAVE。大きさの欄は 0xFFFFFFFF | 先頭 | 未対応 (例外) |
| `BW64` | ITU-R BS.2088 | RF64 と同じ仕組みの 64 ビット版 | 先頭 | 未対応 (例外) |
| `fmt ` | RIFF 1.0 | 形式 | 必須。data より前 | 解釈する |
| `data` | RIFF 1.0 | サンプル | 必須 (`wavl` で代えてもよい) | 生のまま |
| `fact` | RIFF 1.0 / Rev. 3.0 | サンプル数 (DWORD)。将来の項目はこの後ろに足す | PCM 以外の形式と `wavl` で必須 | 生のまま |
| `cue ` | RIFF 1.0 | キューポイントの数 (DWORD) + 24 バイトのレコード × 数 | 任意 | 生のまま |
| `plst` | RIFF 1.0 | 再生区間の数 (DWORD) + 12 バイトのレコード × 数 | 任意 | 生のまま |
| `LIST` `adtl` | RIFF 1.0 | キューポイントに付ける `labl`, `note`, `ltxt`, `file` | 任意 | 生のまま |
| `LIST` `INFO` | RIFF 1.0 | 文字情報 (下の表) | 任意 | 生のまま |
| `LIST` `wavl` | RIFF 1.0 | `data` と `slnt` (無音のサンプル数) を交互に並べたもの | data の代わり | 生のまま |
| `JUNK` | RIFF 1.0 | 埋め草。古くなった情報でもよい | 任意 | 生のまま |
| `PAD ` | Rev. 3.0 (1992-07-15、Microsoft) | 埋め草。次のチャンクを 2K 境界などに揃えるなら、コピーしてもその揃え方を保つ | 任意 | 生のまま |
| `CSET` | RIFF 1.0 | コードページ、国、言語、方言 (各 WORD) | 任意 | 生のまま |
| `DISP` | Rev. 3.0 | Windows のクリップボード形式 (DWORD) + 表示用のデータ。RIFF の直下に置く | 任意、複数可 | 生のまま |
| `inst` | Rev. 3.0 (1992-12-29、IBM) | 原音のノート番号、微調整、音量、使う鍵盤とベロシティの範囲 (7 バイト) | 任意 | 生のまま |
| `smpl` | Rev. 3.0 (1993-11-09) | サンプラー向け情報とループ | 任意 | 生のまま |
| `bext` | EBU Tech 3285 | 放送用の説明・日時・タイムリファレンス | BWF で必須 | 生のまま |
| `mext` | Tech 3285 Supplement 1 | MPEG 音声の付加情報 | BWF の MPEG で必須 | 生のまま |
| `qlty` | Tech 3285 Supplement 2 | 収録時の品質の記録 (Capturing Report) | 任意 | 生のまま |
| `levl` | Tech 3285 Supplement 3 | ピークエンベロープ (区間ごとのピークの値) | 任意 | 生のまま |
| `link` | Tech 3285 Supplement 4 | 複数ファイルに分けた音声のつながり (XML) | 任意 | 生のまま |
| `axml` | Tech 3285 Supplement 5 / BS.2088 | XML のメタデータ | 任意 | 生のまま |
| `dbmd` | Tech 3285 Supplement 6 | Dolby のメタデータ | 任意 | 生のまま |
| `ds64` | Tech 3306 / BS.2088 | 64 ビットの大きさ (レベル 4) | RF64・BW64 で必須、最初のチャンク | (先頭で止まるので届かない) |
| `r64m` | Tech 3306 | 64 ビットの位置を持つマーカー | 任意 | 生のまま |
| `chna` | BS.2088 | トラックと ADM (Audio Definition Model) の ID の対応表 | 任意。data より前 | 生のまま |
| `bxml` | BS.2088-1 で追加 | 圧縮した XML のメタデータ | 任意 | 生のまま |
| `sxml` | BS.2088-1 で追加 | サンプルや部分に結び付いた XML のメタデータ | 任意 | 生のまま |
| `cart` | AES46 | 音声送出システム向けのカート情報 | 任意 | 生のまま |
| `iXML` | 業界の取り決め | 収録現場のメタデータ (XML) | 任意 | 生のまま |
| `ID3 ` / `id3 ` | (公式の定義なし) | ID3v2 タグ。ffmpeg はどちらの綴りも読む | 任意 | 生のまま |

FourCC は大文字小文字と末尾の空白まで含めた 4 バイトの識別子です。知らないチャンクも、親の RIFF の範囲、チャンクの大きさ、奇数長の後の 1 バイトのパディングを確かめてから次へ進みます。cue や smpl の位置はサンプル単位で、バイトオフセットではありません。

## cue・plst・adtl

キューポイントのレコード (24 バイト) は次の順です。

| 位置 | 大きさ | 名前 | 内容 |
|---|---|---|---|
| 0 | 4 | `dwName` | キューポイントの番号。レコードごとに一意 |
| 4 | 4 | `dwPosition` | 再生順で数えたサンプル位置 |
| 8 | 4 | `fccChunk` | キューポイントのあるチャンクの ID。普通は `data` |
| 12 | 4 | `dwChunkStart` | `wavl` の中でのチャンクの位置。data が 1 つなら 0 |
| 16 | 4 | `dwBlockStart` | キューポイントを含むブロックの位置 (バイト)。圧縮形式ではここからデコードを始められる |
| 20 | 4 | `dwSampleOffset` | ブロックの先頭からのサンプル位置 |

`plst` のレコードは `dwName` (4)、`dwLength` (区間のサンプル数、4)、`dwLoops` (繰り返す回数、4) です。`LIST` `adtl` の中では、`labl` (ラベル) と `note` (コメント) が `dwName` + 0 で終わる文字列、`ltxt` が `dwName`、`dwSampleLength`、`dwPurpose` (`scrp` は台本、`capt` は字幕などの FourCC)、国・言語・方言・コードページ (各 2 バイト)、文字列の順です。どれも `dwName` で `cue ` の番号を指します。

## smpl と inst

`smpl` はサンプラーの鍵盤で WAVE を鳴らすための情報で、36 バイトのヘッダ、24 バイトのループ × `cSampleLoops`、`cbSamplerData` バイトの機種独自データの順です。

| 位置 | 名前 | 内容 |
|---|---|---|
| 0 | `dwManufacturer` | MMA のメーカー ID。上位バイトが有効な下位バイトの数 (1 か 3)。Digidesign は 0x01000013、Microsoft は 0x03000041。特定しないなら 0 |
| 4 | `dwProduct` | 製品コード。特定しないなら 0 |
| 8 | `dwSamplePeriod` | 1 サンプルの長さ (ナノ秒)。44.1 kHz なら 22675 |
| 12 | `dwMIDIUnityNote` | 元の音高で鳴るノート番号 (60 が中央の C) |
| 16 | `dwMIDIPitchFraction` | ノートからの半音の端数。0x80000000 が半音の 1/2 (50 セント) |
| 20 | `dwSMPTEFormat` | 0 (オフセットなし)、24、25、29 (30 ドロップ)、30。知らない値は無視 |
| 24 | `dwSMPTEOffset` | `0xhhmmssff`。hh は -23〜23 の符号付き |
| 28 | `cSampleLoops` | ループの数 |
| 32 | `cbSamplerData` | 独自データの大きさ。無ければ 0 |

ループは `dwIdentifier`、`dwType` (0 は順方向、1 は往復、2 は逆方向、3〜31 は予約、32 以上は機種独自)、`dwStart`、`dwEnd` (この位置のサンプルも鳴らす)、`dwFraction` (0x80000000 がサンプルの半分)、`dwPlayCount` (0 は無限に繰り返すサステインループ) の 6 つの DWORD です。

`inst` は 7 バイトで、`bUnshiftedNote` (0〜127)、`chFineTune` (-50〜50 セント)、`chGain` (dB。-6 で振幅が半分)、`bLowNote`、`bHighNote`、`bLowVelocity`、`bHighVelocity` の順です。7 バイトは奇数なので、後ろにパディングが入ります。

## bext (Broadcast Wave Format)

EBU Tech 3285 の `bext` は、固定の 602 バイトの後に、可変長の `CodingHistory` が続きます。

| 位置 | 大きさ | 名前 | 内容 |
|---|---|---|---|
| 0 | 256 | `Description` | 説明。短く表示するソフトのため、要約は最初の 64 文字に書くよう勧めている |
| 256 | 32 | `Originator` | 制作者 |
| 288 | 32 | `OriginatorReference` | 制作者の付けた参照番号 (形式は EBU R 99) |
| 320 | 10 | `OriginationDate` | `yyyy-mm-dd`。区切り文字は何でもよいが `-` `_` `:` 空白 `.` を勧める |
| 330 | 8 | `OriginationTime` | `hh-mm-ss`。区切り文字は日付と同じ |
| 338 | 8 | `TimeReferenceLow` / `High` | 午前 0 時から数えた最初のサンプルの番号 (64 ビット、サンプル単位) |
| 346 | 2 | `Version` | 版。1 か 2 |
| 348 | 64 | `UMID` | SMPTE 330M の UMID。32 バイトの基本 UMID なら後ろ 32 バイトは 0 |
| 412 | 2 | `LoudnessValue` | 統合ラウドネス (LUFS) × 100 の符号付き整数 |
| 414 | 2 | `LoudnessRange` | ラウドネスレンジ (LU) × 100 |
| 416 | 2 | `MaxTruePeakLevel` | 最大トゥルーピーク (dBTP) × 100 |
| 418 | 2 | `MaxMomentaryLoudness` | モーメンタリーの最大 (LUFS) × 100 |
| 420 | 2 | `MaxShortTermLoudness` | ショートタームの最大 (LUFS) × 100 |
| 422 | 180 | `Reserved` | 版 1・2 では 0 |
| 602 | 可変 | `CodingHistory` | 符号化の履歴。CR/LF で終わる行の列 (形式は EBU R 98) |

- 文字列の欄は、長さが足りないとき 0 で終わります。欄いっぱいなら 0 は入りません。
- ラウドネスの各欄で、使わないものは 0x7FFF にします。有効な範囲は -99.99〜99.99 (0xD8F1〜0xFFFF と 0x0000〜0x270F) で、範囲外の値も無視します。
- `TimeReference` は 338 バイト目にあり、4 の倍数の位置ではありません。C の構造体で読むなら詰めて (packed) 宣言します。
- 版の歴史: 版 0 が 1997 年、版 1 (予約 254 バイトのうち 64 バイトを UMID に) が 2001 年 7 月、版 2 (残り 190 バイトのうち 10 バイトをラウドネスに) が 2011 年 5 月です。どの版も前後の版で読めます。

## 特別な値

| 場所 | 値 | 意味 |
|---|---|---|
| パディング | 0x00 | 奇数長のチャンクの後に置く 1 バイト。値は 0 と決まっている |
| RIFF・data の大きさ | 0xFFFFFFFF | RF64・BW64 では「ds64 の 64 ビットの値を見よ」。ふつうの RIFF では書き終わらなかったストリームに残る値 (ffmpeg は 0 と同じく「ファイルの最後まで」とみなす) |
| 8 ビット PCM | 0x80 | 無音 (中点)。8 ビット以下は符号なし |
| 16 ビット PCM | 0x7FFF / -0x8000 | 最大 / 最小。9 ビット以上は符号付きで、中点は 0 |
| PCM の余りのビット | 0 | 12 ビットのサンプルなら 2 バイトの上位 12 ビットに入れ、下位 4 ビットは 0 |
| `wFormatTag` | 0x0000 / 0xFFFE / 0xFFFF | 未知 / SubFormat を見よ / 開発中 |
| `cbSize` | 0 | 拡張なし。PCM 以外では 0 でも欄そのものは必要 |
| `cbSize` (EXTENSIBLE) | 22 | Samples + マスク + GUID の大きさ |
| `wBitsPerSample` (EXTENSIBLE) | 0 | 可変ビットレートの形式 |
| `wSamplesPerBlock` | 0 | ブロックごとのサンプル数が可変 |
| `dwChannelMask` | 0 | 位置を割り当てず、出力ポートに順に送る |
| `dwChannelMask` | 最上位ビットが 1 | どの配置にも対応する (装置の能力の表明) |
| SubFormat | `xxxxxxxx-0000-0010-8000-00aa00389b71` | 先頭の 32 ビットが形式タグの GUID。PCM は `00000001-…`、浮動小数点は `00000003-…` |
| `slnt` | サンプル数 | 無音。0 の並びではなく、直前の値を保つ (0 にするとクリック音が出ることがある) |
| `dwPlayCount` (smpl) | 0 | 無限ループ |
| `dwMIDIPitchFraction` (smpl) | 0x80000000 | 50 セント |
| bext のラウドネス | 0x7FFF | その値を使わない |
| `JUNK` の大きさ | 28 以上 | 後で `ds64` に書き換える予定の場所 (BS.2088) |
| `wCodePage` (CSET) | 0 | ISO 8859/1 |

IO_WAV がフィールド単位で読み出す範囲は [[設計|Design]] にあります。


# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 12 バイトが `RIFF`・大きさ・`WAVE` であることを確かめます。
2. チャンクを順に読みます。知らない ID のチャンクは大きさの分 (奇数なら +1) 読み飛ばします。fmt と data がいちばん前にあるとは限りません。
3. fmt チャンクを data チャンクより先に見つけます (仕様では fmt が先)。
4. fmt の長さと形式タグを見て、どこまで読むかを決めます。18 バイト以上なら `cbSize` を読み、その長さだけ追加情報を読みます。

IO_WAV はチャンクを順に読み、奇数の大きさの後のパディングも読み飛ばします。fmt の読み方には制限があります (下の「IO_WAV でどこまで読めるか」)。

## 4 GiB を超える WAV (RF64)

RIFF の大きさは 4 バイトなので、4 GiB を超えるファイルは表せません。
そのための拡張が EBU Tech 3306 の RF64 です。先頭を `RF64` にし、大きさの欄を `0xFFFFFFFF` にして、本当の大きさを `ds64` チャンク (8 バイトの RIFF の大きさ、data の大きさ、サンプル数) に入れます。

```
% ffmpeg -f lavfi -i "sine=..." -rf64 always rf64.wav
% xxd rf64.wav | head -3
00000000: 5246 3634 ffff ffff 5741 5645 6473 3634  RF64....WAVEds64
00000010: 1c00 0000 9800 0000 0000 0000 5000 0000  ............P...
00000020: 0000 0000 2800 0000 0000 0000 0000 0000  ....(...........
```

IO_WAV は RF64 を読めません (`must be start with WAVE` で止まります)。

### ds64 チャンクの中身

| 位置 | 大きさ | RF64 (EBU Tech 3306) | BW64 (ITU-R BS.2088-2) |
|---|---|---|---|
| 0 | 8 | `riffSize` (Low, High の順) | `bw64Size` |
| 8 | 8 | `dataSize` | `dataSize` |
| 16 | 8 | `sampleCount` (fact の代わり) | `dummy` (読むときは無視、書くときは 0) |
| 24 | 4 | `tableLength` | `tableLength` |
| 28 | 12 × `tableLength` | ほかの 4 GiB を超えるチャンクの ID と 64 ビットの大きさ | 同じ |

32 ビットの欄が 0xFFFFFFFF (-1) なら ds64 の 64 ビットの値を使い、そうでなければ 32 ビットの値を使います。BW64 には fact が無いので `sampleCount` の位置は `dummy` になっていますが、RF64 と同じ並びを保つために欄は残っています。上の `rf64.wav` では ds64 の大きさが 0x1c (28)、`riffSize` 0x98、`dataSize` 0x50、`sampleCount` 0x28 (40)、`tableLength` 0 です。

![RIFF から RF64 への書き換え](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-rf64.svg)

録音しながら 4 GiB を超えるかどうかは、最初には分かりません。そこで Tech 3306 は、RIFF で書き始めるときに最初のチャンクとして ds64 と同じ大きさの `JUNK` を置き、4 GiB を超えたら次のように書き換える方法を決めています。

1. `JUNK` の ID を `ds64` に変え、RIFF の大きさ、data の大きさ、サンプル数を入れる。
2. 32 ビットの RIFF・data・サンプル数の欄を 0xFFFFFFFF にする。
3. 先頭の `RIFF` を `RF64` に変える。

既存の `cue ` は 32 ビットの位置しか持てないので、RF64 では最初の 4 GiB の中しか指せません。そのために `r64m` が加えられています。

## よくある落とし穴

- 大きさが 0xFFFFFFFF: パイプに書き出した WAV (たとえば `ffmpeg ... -f wav - | cat > pipe.wav`) は、書く時点で全体の大きさが分からないので、RIFF と data の大きさが `0xFFFFFFFF` のままです。data はファイルの最後まで、として扱う読み手もあります。IO_WAV は大きさのとおりに読もうとして、`WARNING: getData: ...` を出し、data チャンクを `Data` 無しで終えます。
- RIFF の大きさが合っていない: 後ろにほかのデータを付けたファイルや、切れたファイルがあります。
- 奇数の大きさのパディング: パディングを入れないで書くソフトがあります。その後のチャンクが 1 バイトずれて読めなくなります。
- fmt の長さ: PCM でも 18 バイト (cbSize = 0) の fmt があります。逆に 16 バイトの決め打ちで読むと、ほかの形式を読み違えます。
- 3 チャンネル以上や 24 ビット: 形式タグ 1 (PCM) は 1〜2 チャンネル・8 か 16 ビット用で、それを超えるものは WAVEFORMATEXTENSIBLE で表します。それでも形式タグ 1 のまま書くソフトがあります。
- data の後のチャンク: LIST や `id3 ` などのチャンクが data の後ろに付くことがあります。data の後で読むのをやめると、それを見落とします。
- 放送用の拡張: 放送局の WAV (BWF, EBU Tech 3285) には `bext` チャンク (説明・日時・タイムコード) が入っています。

## 安全

WAV を読むプログラムでは、次の点に気を付けます。

- 大きさを信用しない: チャンクの大きさがファイルの残りより大きいことがあります。その大きさで領域を確保したり読んだりしないようにします。
- 0 での割り算: ブロックの大きさやチャンネル数が 0 のファイルがあります。長さ (秒) やサンプル数を計算するときに 0 で割らないようにします。
- 値の組み合わせ: ブロックの大きさ・チャンネル数・ビット数が食い違うと、バッファの大きさを間違えます。PCM なら「ブロックの大きさ = チャンネル数 × ビット数 ÷ 8」を確かめます。

## 実装による違い (ffmpeg)

ffmpeg の `libavformat/wavdec.c`、`riffdec.c`、`riffenc.c` (2026 年 12 月の master) の読み書きの癖です。

- 先頭は `RIFF`、`RIFX`、`RF64`、`BW64` を受け付けます。RF64・BW64 では最初のチャンクが `ds64` (24 バイト以上) でないと失敗します。
- `fmt ` は最初の 1 つだけを読み、2 つ目以降は警告を出して無視します。中身が 14 バイト未満なら失敗し、14 バイト (WAVEFORMAT) ならビット数を 8 とみなします。
- RIFF の data の大きさが 0 か 0xFFFFFFFF なら、`Ignoring maximum wav data size, file may be invalid` と警告し、ファイルの最後まで data とみなします。シークできない入力では data の後のチャンクを探しません。
- `LIST` と小文字の `list`、`ID3 ` と `id3 ` を同じに扱います。ファイルの前に ID3v2 タグが付いた WAV も読み、その長さが奇数でも偶数境界の計算を合わせます。
- SubFormat の GUID は、標準の基底 (`…-0000-0010-8000-00aa00389b71`) のほか、アンビソニックス用の基底と、ずれて書かれた「壊れた」基底も、先頭の 32 ビットを形式タグとして読みます。
- 書き出しでは、チャンネル配置がモノラル・ステレオ以外のとき、サンプリング周波数が 48000 Hz を超えるとき、1 サンプルが 16 ビットを超えるとき (浮動小数点の形式タグ 3 を除く) などに WAVEFORMATEXTENSIBLE を使います。
- `-ignore_length 1` で data の大きさを無視できます。

## 脆弱性の例

WAV を読む主要なライブラリでも、壊れたファイルで落ちる不具合が見つかっています。

| CVE | 対象 | 内容 (NVD の記述) |
|---|---|---|
| CVE-2017-14634 | libsndfile 1.0.28 | `double64_init()` の 0 での割り算。細工した音声ファイルで DoS |
| CVE-2017-14245 | libsndfile 1.0.28 | `d2alaw_array()` の範囲外読み込み。NaN・無限大の浮動小数点値の扱いの誤り |
| CVE-2018-19758 | libsndfile 1.0.28 | `wav.c` の `wav_write_header()` のヒープの範囲外読み込み |
| CVE-2019-3832 | libsndfile | CVE-2018-19758 の修正が不完全で、`wav_write_header()` の範囲外読み込みが残っていた |
| CVE-2018-13139 | libsndfile 1.0.28 | `psf_memset()` のスタックバッファオーバーフロー。`sndfile-deinterleave` で起きる |

上の「安全」の 0 での割り算と大きさの検査は、こうした実例に当たります。

## 道具

| 道具 | 使い方 |
|---|---|
| `ffprobe -show_streams file.wav` | 形式・チャンネル数・周波数などを出す |
| `sox --i file.wav` | 同じく、形式の概要を出す |
| `xxd file.wav \| head` | 先頭のチャンクをバイト列で見る |
| `ffmpeg -i in.wav -c:a pcm_s16le out.wav` | 16 ビット PCM の素直な WAV に作り直す |
| `php sample/wavdump.php -f file.wav` | IO_WAV でチャンクの並びと fmt を出す (`-h` でバイト列も) |

## IO_WAV でどこまで読めるか

チャンクの並び、fmt の 3 つの長さ、奇数の大きさの後のパディングを読み、書き換えた内容を `build()` で WAV に書き出せます (大きさは計算し直し、パディングは元の値を保つ)。
fmt が 18 バイトより長いと、ADPCM 以外はすべて WAVEFORMATEXTENSIBLE として読みます。そのほかの制限は README の [既知の制限](https://github.com/yoya/IO_WAV#既知の制限) にあります。

## 5 サンプルの直後に 6 バイト目がある理由

`pcm8_odd.wav` の data は `80 90 A0 70 60` です。8 ビット・モノラルの PCM なので 5 バイトで 5 サンプル、先頭の `80` が無音のレベルです。チャンクの大きさは 5 ですが、次の `cue ` の FourCC は 6 バイト先にあります。6 バイト目は RIFF の偶数境界に合わせるパディングで、再生時間には数えません。

直後の `cue ` の中身は 4 バイトの 0 で、キューポイントの数は 0 です。ファイルの最後までを PCM とみなす読み方では、パディングの `00` が負の最大振幅のサンプルになり、続く FourCC まで音に混ざります。

[テストデータ生成コード](https://github.com/yoya/IO_WAV/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_WAV/blob/master/tests/run.php)

## うんちく

![WAV 関連の仕様の系譜](https://raw.githubusercontent.com/wiki/yoya/IO_WAV/images/wav-lineage.svg)

- RIFF の名前: RIFF 1.0 は、構造が Electronic Arts の IFF (EA IFF 85) に似ていて、名前の "interchange file format" は IFF に由来すると書いています。チャンクを偶数境界に揃えるのも、速さのほか EA IFF との互換のためです。RIFF の整数は Intel の並び (リトルエンディアン) で、Motorola の並びの版として `RIFX` も定義されましたが、1.0 の時点で `RIFX` の種類は 1 つも登録されていませんでした。
- OS/2 との共通仕様: RIFF 1.0 は IBM と Microsoft の共同の文書 (1991 年 8 月) で、OS/2 と Windows の両方に共通のマルチメディア仕様として出されました。1.0 に載っている形式タグは、Microsoft の PCM と IBM の 3 つ (0x0101〜0x0103) だけです。
- fact の欄の名前: 1.0 では fact の欄は `dwFileSize` という名前で、注釈は「サンプル数」でした。1994 年の改訂で `dwSampleLength` に改められています。
- 1.0 の誤植: 1.0 は PCM の 1 秒あたりのバイト数を `wChannels x wBitsPerSecond x wBitsPerSample / 8` と書いています。`wBitsPerSecond` という欄は無く、サンプリング周波数の誤りです。
- 3 チャンネル以上: 1.0 は 3 チャンネル以上のスピーカーの割り当てを「未定義」としていました。Microsoft は後に WAVEFORMATEXTENSIBLE のマスクで決めましたが、形式タグ 1 (PCM) で 3 チャンネル以上のときの割り当ては、今も文書にしないと明言しています。同期した複数のモノラル音を 1 つにまとめたファイルと、5.1ch のファイルの両方が実在し、どちらかを壊さずには既定を決められないためです。
- smpl の作者: Rev. 3.0 によると `smpl` は Digidesign、Sonic Foundry、Turtle Beach の 3 社が 1993 年 11 月 9 日に加えたものです (文書の綴りは "Sonic Foundary")。`inst` は IBM が 1992 年 12 月 29 日に加えました。
- `levl` の ID の書き方: Tech 3285 Supplement 3 は、ID を `DWORD ckID = "levl"` と書くと C コンパイラによって文字の並びが変わるので、`char ckID[4]` と定義すると注記しています。複数文字の文字定数の値は処理系依存だからです。
- 形式タグの文字: 形式タグはリトルエンディアンで入るので、0x674F (Ogg Vorbis モード 1) はファイル上で `4F 67` = `Og`、0x704F (Opus) は `4F 70` = `Op` になります。

## 仕様

- [Multimedia Programming Interface and Data Specifications 1.0](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/Docs/riffmci.pdf) (IBM・Microsoft, 1991。RIFF と WAVE の元の仕様)
- [WAVEFORMATEX](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) / [WAVEFORMATEXTENSIBLE](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatextensible) (Microsoft)
- [New Multimedia Data Types and Data Techniques, Revision 3.0](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/Docs/RIFFNEW.pdf) (Microsoft, 1994-04-15。fact の改名、smpl、inst、PAD、DISP、ADPCM など)
- [Multiple channel audio data and WAVE files](https://learn.microsoft.com/en-us/previous-versions/windows/hardware/design/dn653308(v=vs.85)) (Microsoft。WAVEFORMATEXTENSIBLE とチャンネルマスク)
- [mmreg.h の抜粋](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/Docs/Pages%20from%20mmreg.h.pdf) (Windows Kits 10.0.15063。形式タグと INFO の ID)
- [RFC 2361: WAVE and AVI Codec Registries](https://www.rfc-editor.org/rfc/rfc2361.txt) (1998)
- [EBU Tech 3285 v2 (BWF)](https://tech.ebu.ch/docs/tech/tech3285.pdf) と Supplement [1](https://tech.ebu.ch/docs/tech/tech3285s1.pdf)・[2](https://tech.ebu.ch/docs/tech/tech3285s2.pdf)・[3](https://tech.ebu.ch/docs/tech/tech3285s3.pdf)・[4](https://tech.ebu.ch/docs/tech/tech3285s4.pdf)・[5](https://tech.ebu.ch/docs/tech/tech3285s5.pdf)・[6](https://tech.ebu.ch/docs/tech/tech3285s6.pdf)
- [EBU Tech 3306 (MBWF / RF64)](https://tech.ebu.ch/docs/tech/tech3306v1_1.pdf) (2009)
- [ITU-R BS.2088-2 (BW64)](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2088-2-202511-I!!PDF-E.pdf)
- ffmpeg の [wavdec.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/wavdec.c)、[riffdec.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/riffdec.c)、[riffenc.c](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/riffenc.c)、[riff.h](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/riff.h)
- NVD: [CVE-2017-14634](https://nvd.nist.gov/vuln/detail/CVE-2017-14634)、[CVE-2017-14245](https://nvd.nist.gov/vuln/detail/CVE-2017-14245)、[CVE-2018-19758](https://nvd.nist.gov/vuln/detail/CVE-2018-19758)、[CVE-2019-3832](https://nvd.nist.gov/vuln/detail/CVE-2019-3832)、[CVE-2018-13139](https://nvd.nist.gov/vuln/detail/CVE-2018-13139)
- [WAVE の解説と資料集](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html) (McGill 大学)
