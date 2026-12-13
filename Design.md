[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]]、バイトの並びは [[WAV 形式|Format]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_WAV` (`IO/WAV.php`) | WAV ファイル全体。`parse()`, `dump()`, `build()`, `getFormatName()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き (`getUI32LE()`, `putUI32LE()`, `hexdump()` など) |

`IO/WAV.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## データの持ち方

| プロパティ | 内容 |
|---|---|
| `_wavdata` | `parse()` に渡したバイト列 |
| `_RIFFLength` | RIFF ヘッダの大きさ。先頭が `RIFF` でなく `WAVE` で始まるデータでは `false` |
| `_wavChunks` | チャンクの配列 (ファイルの中の順) |

`_wavChunks` の各要素は次のキーを持つ配列です。

| キー | 内容 |
|---|---|
| `ChunkID` | 4 文字の ID (`fmt `, `data`, `LIST` など。`fmt ` は末尾が空白) |
| `ChunkSize` | 中身の大きさ (8 バイトのチャンクヘッダと詰め物を含まない) |
| `_chunkOffset` | チャンクヘッダの、ファイル先頭からの位置 |
| `_chunkSize` | `ChunkSize` と同じ値 |
| `Data` | fmt 以外のチャンクの中身 (バイト列)。途中で切れたチャンクには無い |
| fmt の値 | 下の表 |

fmt チャンクは、大きさによって読むフィールドが増えます。

| 大きさ | 読むフィールド | 構造体 |
|---|---|---|
| 14 以上 | `FormatTag`, `Channels`, `SamplesPerSec`, `AvgBytesPerSec`, `BlockAlign` | WAVEFORMAT |
| 16 以上 | + `BitsPerSample` | PCMWAVEFORMAT |
| 18 以上 | + `cbSize` | WAVEFORMATEX |
| 拡張部が 4 バイト以上, `FormatTag` が ADPCM (2) | + `SamplesPerBlock`, `NumCoef` | ADPCMWAVEFORMAT (係数の表は読まない) |
| 拡張部が 22 バイト以上, `FormatTag` が EXTENSIBLE (0xFFFE) | + `ValidBitsPerSample`, `ChannelMask`, `SubFormat` (16 バイトの GUID) | WAVEFORMATEXTENSIBLE |

拡張部の大きさは、チャンクの残り (大きさ - 18) と `cbSize` の小さい方です。どちらかに収まらなければ、拡張部のフィールドは読みません。ADPCM と EXTENSIBLE 以外 (MPEGLAYER3 など) の拡張部も読みません。読まなかった拡張部は、`build()` が元の入力から写します。実際のファイルの大きさは 14, 16, 18, 40 (と ADPCM の 50 など) です。図は [[WAV 形式|Format]] の「fmt チャンクの 3 つの長さ」にあります。

## parse の流れ

```mermaid
flowchart TD
    A["parse($wavdata)"] --> B{"先頭 4 バイトが RIFF?"}
    B -- はい --> C["_RIFFLength を UI32LE で読み、次の 4 バイトへ"]
    B -- いいえ --> D
    C --> D{"4 バイトが WAVE?"}
    D -- いいえ --> X["Exception: must be start with WAVE"]
    D -- はい --> E{"残りが 8 バイト以上?"}
    E -- いいえ --> Z["終わり"]
    E -- はい --> F["ChunkID, ChunkSize を読む"]
    F --> G{"ChunkID"}
    G -- "fmt " --> H["大きさに応じて fmt の値を読む"]
    G -- それ以外 --> I["中身を Data に読む"]
    H --> J["_wavChunks に追加"]
    I --> J
    J --> K["次のチャンクへ: 位置 + 8 + ChunkSize + (ChunkSize が奇数なら 1)"]
    K --> E
```

- 次のチャンクの位置は、読んだバイト数ではなく `ChunkSize` から計算します。fmt に読まないフィールドが残っていても、次のチャンクの先頭から読み直せます。
- RIFF ヘッダの大きさは使わず、データの終わりまで読みます。

## build の流れ

1. `_wavChunks` を順に書く。チャンクごとに:
   - `fmt ` は、チャンクにあるキーの分だけフィールドを書く (`BitsPerSample` が無ければ 14 バイト、`cbSize` が無ければ 16 バイト、など)。入力のチャンクの方が長ければ、残り (ADPCM の係数など) を `_wavdata` の `_chunkOffset` の位置から写す。
   - それ以外は `Data` を書く。
   - `ChunkSize` は書いた中身の長さ。奇数なら詰め物の 1 バイトを足す。値は入力にあったもの (0 以外でも)、無ければ 0。
2. `_RIFFLength` が `false` なら `WAVE` から、そうでなければ `RIFF` + 大きさ (4 + チャンクの合計) + `WAVE` を前に付ける。

`_chunkOffset` の無いチャンク (自分で足したもの) は、`ChunkID` と `Data` だけで書けます。何も変えなければ元と同じバイト列になります (例外は「既知の制限」)。

## エラーの扱い

| 状況 | 動き |
|---|---|
| 先頭が `WAVE` (か `RIFF` + 大きさ + `WAVE`) でない | `Exception("must be start with WAVE")`。RF64 もこれになる |
| チャンクの途中でデータが切れている | `WARNING: ...` を標準エラーに出し、読めたところまでのチャンク (`Data` は無し) を加えて終わる |
| fmt が 14 バイトより短い | `WARNING: too short fmt chunk ...` を標準エラーに出し、fmt の値を持たないチャンク (`ChunkID`, `ChunkSize` だけ) を加えて読み進める。このチャンクは `build()` で `Exception("build: incomplete fmt header")` になる |
| PCM の fmt が 16 バイトより長い | `Warning: too long fmt chunk for audio format PCM` を標準エラーに出して読み進める |
| `build()` で書き戻せないチャンク (途中で切れた、`Data` が無い、`ChunkID` が 4 バイトでない、fmt のフィールドが入力のチャンクより長い) | `Exception("build: chunk[i](ID) ...")` |

警告は `fprintf(STDERR, ...)` で直接出すので、呼び出し側で止めることはできません。

## dump の形

`dump()` は `RIFF container Length:` の行、`WAVE Chunks(count:N)` の行のあと、チャンクごとに `Chunk[i] ID:... Size:...` と、fmt なら値、それ以外なら `Data(size:...)` を出します (例は [[利用方|Usage]])。`hexdump` オプションが真なら、`RIFF container Length:` の行の後に RIFF ヘッダ (12 バイト、`RIFF` が無いデータでは `WAVE` の 4 バイト) を、各チャンクの情報の後にそのチャンクのヘッダ・中身・詰め物を、`_wavdata` から IO_Bit の `hexdump()` で出します。

# 既知の制限

- MPEGLAYER3 など、ADPCM・EXTENSIBLE 以外の拡張部は解釈せず、元のバイト列を保ちます。
- ADPCM の係数 (`NumCoef` 個) は読みません。
- `fact`, `LIST` などの中身は解釈せず、`Data` のまま持ちます。
- RIFF ヘッダの大きさがファイルの大きさと合っているかは確かめません。
- 先頭が `RIFF` でないデータでは、dump の `RIFF container Length:` の値が空になります。
- `build()` の出力が元と同じバイト列にならない入力: RIFF ヘッダの大きさがファイルの大きさと合わないもの (計算し直す)、最後のチャンクの詰め物の 1 バイトが無いもの (0 を足す)、最後のチャンクの後に 8 バイト未満の余りがあるもの (書かない)。
- RF64 と、大きさが 0xFFFFFFFF のまま書き出された WAV は読めません。
