[[Home]] > [[WAV 形式|Format]]

# WAV 形式

WAV (RIFF/WAVE) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_WAV で読みたい人は「レベル 3」から読んでください。
IO_WAV の使い方は [README](https://github.com/yoya/IO_WAV#readme) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | WAV を使ったことがある人 | WAV とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | fmt チャンクの 3 つの長さ、形式タグ、LIST・fact チャンク |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、RF64、落とし穴、安全、道具 |

例に使う `test.wav` は、ffmpeg で作った 440 Hz の正弦波 (8000 Hz、モノラル、16 ビット、0.005 秒) に、曲名 `hello` を付けた 172 バイトのファイルです。`ext.wav` は 6 チャンネル・24 ビットで作ったものです。

# レベル 1: 入門

## WAV とは

WAV は、音のデータ (多くは圧縮していない PCM) を入れる形式です。
1991 年に IBM と Microsoft が出した "Multimedia Programming Interface and Data Specifications 1.0" で定められた RIFF という入れ物の上に作られています。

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

1. **RIFF ヘッダ**: `RIFF`、残りの大きさ、種類 `WAVE` の 12 バイト。
2. **fmt チャンク**: 形式 (PCM など)、チャンネル数、サンプリング周波数、ビット数。
3. **data チャンク**: サンプルの並び。ステレオなら左・右・左・右…と交互に入ります。
4. そのほか、曲名などを入れる LIST チャンクなどが入ることがあります。

# レベル 2: 基礎

## チャンクの見分け方

どのチャンクも「4 文字の ID」「4 バイトの大きさ」「中身」の順です。大きさには 8 バイトのヘッダを含みません。
大きさが奇数のときは、後ろに 1 バイトの詰め物が入ります (詰め物は大きさに含みません)。

| ID | 中身 |
|---|---|
| `RIFF` | ファイル全体。中身の先頭 4 バイトが種類 `WAVE` |
| `fmt ` (最後は空白) | 音の形式 |
| `data` | サンプル |
| `LIST` | 中身の先頭 4 バイトが種類。`INFO` なら曲名などの文字情報 |
| `fact` | 圧縮した形式でのサンプル数 |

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
- LIST の中の `ISFT` は大きさが 13 (奇数) なので、83 バイト目に詰め物の `00` が 1 つ入っています。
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

- **有効ビット数**: ビット数 (入れ物の大きさ、8 の倍数) のうち、実際に使うビット数。20 ビットの音を 24 ビットの入れ物に入れるなら 20 です。
- **チャンネルマスク**: どのチャンネルがどのスピーカーかを表すビット。0x1 が前左、0x2 が前右、0x4 が前中央、0x8 が低音 (LFE)、0x10 が後左、0x20 が後右…で、data の中のチャンネルはビットの低い順に並びます。`ext.wav` の 0x3f は 5.1ch です。
- **SubFormat**: PCM なら `00000001-0000-0010-8000-00aa00389b71`。最初の 3 つの区切りはリトルエンディアンで入るので、ファイルのバイト列は `01 00 00 00 00 00 10 00 80 00 00 aa 00 38 9b 71` です。IO_WAV はバイト列のまま持ちます。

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

## サンプルの並び

data チャンクのサンプルは、ブロック (全チャンネルの 1 サンプル分) ごとに、チャンネル 1、チャンネル 2… の順に並びます。
8 ビットの PCM は符号なし (無音が 128)、9 ビット以上は符号付き (無音が 0) です。

## LIST チャンクと fact チャンク

**LIST チャンク**の中身は、4 文字の種類の後に、小さなチャンクが並んだものです。種類が `INFO` なら、文字情報が入ります。文字列は 0 で終わります。

| ID | 内容 |
|---|---|
| `INAM` | 曲名 |
| `IART` | 作者 |
| `ICMT` | コメント |
| `ICOP` | 著作権 |
| `ICRD` | 作成日 |
| `ISFT` | 作ったソフト |

**fact チャンク**は、圧縮した形式 (PCM 以外) で、サンプル数 (4 バイト) を入れます。

IO_WAV は、どちらも中身をバイト列 (`Data`) のまま持ちます。

### 音声以外を含む主要チャンク

RIFF/WAVE はチャンクを追加できるコンテナです。WAVE のチャンクは、音声を復元するためのもの、再生位置やループなどの意味を付けるもの、説明メタデータに分かれます。代表的な FourCC は次のとおりです。

| チャンク | 情報 | 意味・関係 |
|---|---|---|
| fmt (末尾に空白) | 音声形式 | サンプル形式、チャンネル数、レート、ブロック整列を定義。data の解釈に必須 |
| data | 音声フレーム | インターリーブされたサンプル列。ブロック単位でフレームを区切る |
| fact | サンプル数 | 非 PCM 形式などで展開後のサンプルフレーム数を記録 |
| LIST/INFO | 基本メタデータ | INAM/IART/ICMT/ICOP/ICRD/ISFT などの名前・作者・コメント・権利・日付・作成ソフト |
| cue (末尾に空白) | キューポイント | 音声中の位置に識別番号を付ける。ラベル類は LIST/adtl の labl, note, ltxt と対応しうる |
| smpl | サンプラー情報 | MIDI unity note, fine tune, sample period, loop/table data。ループ範囲はサンプル位置で示す |
| bext | Broadcast Wave metadata | 放送制作の説明、起源日時、時刻参照、UMID、loudness 情報など |
| iXML, axml, cart | 制作・放送メタデータ | XML 系制作メモや放送カート情報。音声サンプルとは別のメタデータ |
| ds64 | RF64 サイズ拡張 | RF64 の 64 ビット RIFF/data サイズと追加 data chunk サイズ表。先頭側に置く |
| JUNK, PAD (末尾に空白) | 予約・パディング | メタデータ領域の確保やチャンク境界調整に使われ、音声内容ではない |

FourCC は大文字小文字・末尾空白まで含めて 4 バイトの識別子です。未知のチャンクを読む際も、親 RIFF の範囲、チャンク長、奇数長の 1 バイト padding を検証して次のチャンクへ進みます。cue や smpl の位置はサンプルフレーム単位であり、単純にバイトオフセットとして扱えません。

これらは WAVE エコシステムで使われる代表例で、拡張チャンクの名前空間は開放されています。IO_WAV が各チャンクの意味まで解析するかは [[設計|Design]] の対応範囲を参照してください。


# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 12 バイトが `RIFF`・大きさ・`WAVE` であることを確かめます。
2. チャンクを順に読みます。知らない ID のチャンクは大きさの分 (奇数なら +1) 読み飛ばします。fmt と data がいちばん前にあるとは限りません。
3. fmt チャンクを data チャンクより先に見つけます (仕様では fmt が先)。
4. fmt の長さと形式タグを見て、どこまで読むかを決めます。18 バイト以上なら `cbSize` を読み、その長さだけ追加情報を読みます。

IO_WAV はチャンクを順に読み、奇数の大きさの後の詰め物も読み飛ばします。fmt の読み方には制限があります (下の「IO_WAV でどこまで読めるか」)。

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

## よくある落とし穴

- **大きさが 0xFFFFFFFF**: パイプに書き出した WAV (たとえば `ffmpeg ... -f wav - | cat > pipe.wav`) は、書く時点で全体の大きさが分からないので、RIFF と data の大きさが `0xFFFFFFFF` のままです。data はファイルの最後まで、として扱う読み手もあります。IO_WAV は大きさのとおりに読もうとして、`WARNING: getData: ...` を出し、data チャンクを `Data` 無しで終えます。
- **RIFF の大きさが合っていない**: 後ろにほかのデータを付けたファイルや、切れたファイルがあります。
- **奇数の大きさの詰め物**: 詰め物を入れないで書くソフトがあります。その後のチャンクが 1 バイトずれて読めなくなります。
- **fmt の長さ**: PCM でも 18 バイト (cbSize = 0) の fmt があります。逆に 16 バイトの決め打ちで読むと、ほかの形式を読み違えます。
- **3 チャンネル以上や 24 ビット**: 形式タグ 1 (PCM) は 1〜2 チャンネル・8 か 16 ビット用で、それを超えるものは WAVEFORMATEXTENSIBLE で表します。それでも形式タグ 1 のまま書くソフトがあります。
- **data の後のチャンク**: LIST や `id3 ` などのチャンクが data の後ろに付くことがあります。data の後で読むのをやめると、それを見落とします。
- **放送用の拡張**: 放送局の WAV (BWF, EBU Tech 3285) には `bext` チャンク (説明・日時・タイムコード) が入っています。

## 安全

WAV を読むプログラムでは、次の点に気を付けます。

- **大きさを信用しない**: チャンクの大きさがファイルの残りより大きいことがあります。その大きさで領域を確保したり読んだりしないようにします。
- **0 での割り算**: ブロックの大きさやチャンネル数が 0 のファイルがあります。長さ (秒) やサンプル数を計算するときに 0 で割らないようにします。
- **値の組み合わせ**: ブロックの大きさ・チャンネル数・ビット数が食い違うと、バッファの大きさを間違えます。PCM なら「ブロックの大きさ = チャンネル数 × ビット数 ÷ 8」を確かめます。

## 道具

| 道具 | 使い方 |
|---|---|
| `ffprobe -show_streams file.wav` | 形式・チャンネル数・周波数などを出す |
| `sox --i file.wav` | 同じく、形式の概要を出す |
| `xxd file.wav \| head` | 先頭のチャンクをバイト列で見る |
| `ffmpeg -i in.wav -c:a pcm_s16le out.wav` | 16 ビット PCM の素直な WAV に作り直す |
| `php sample/wavdump.php -f file.wav` | IO_WAV でチャンクの並びと fmt を出す (`-h` でバイト列も) |

## IO_WAV でどこまで読めるか

チャンクの並び、fmt の 3 つの長さ、奇数の大きさの詰め物を読み、書き換えた内容を `build()` で WAV に書き出せます (大きさは計算し直し、詰め物は元の値を保つ)。
fmt が 18 バイトより長いと、ADPCM 以外はすべて WAVEFORMATEXTENSIBLE として読みます。そのほかの制限は README の [既知の制限](https://github.com/yoya/IO_WAV#既知の制限) にあります。

## 5 サンプルの直後に 6 バイト目がある理由

`pcm8_odd.wav` の data は `80 90 A0 70 60`。8 bit モノラル PCM なので 5 バイトで 5 サンプル、先頭の `80` が無音レベルになる。チャンク長は 5 だが、次の `cue ` の FourCC は 6 バイト先にある。6 バイト目は RIFF の偶数境界合わせで、再生時間には加算しない。

直後の `cue ` のデータは 4 バイトのゼロで、キューポイント数は 0。ファイル末尾までを PCM とみなす読み方では、パディングの 00 が大きな負振幅に相当する余計なサンプルになり、続く FourCC まで音に混ざる。

[テストデータ生成コード](https://github.com/yoya/IO_WAV/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_WAV/blob/master/tests/run.php)

## 仕様

- [Multimedia Programming Interface and Data Specifications 1.0](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/Docs/riffmci.pdf) (IBM・Microsoft, 1991。RIFF と WAVE の元の仕様)
- [WAVEFORMATEX](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) / [WAVEFORMATEXTENSIBLE](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatextensible) (Microsoft)
- EBU Tech 3306 (RF64)、EBU Tech 3285 (BWF)
- [WAVE の解説と資料集](https://mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html) (McGill 大学)
