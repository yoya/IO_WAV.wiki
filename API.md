[[Home]] > [[機能|API]]

# 機能

公開メソッド・定数・プロパティの一覧です。`_wavChunks` の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## メソッド

| メソッド | 内容 |
|---|---|
| `parse($wavdata)` | WAV のデータを読み、`_wavdata`, `_RIFFLength`, `_wavChunks` に入れる。先頭が WAVE でないと `Exception` |
| `dump($opts = [])` | 構造を標準出力に表示する。`$opts['hexdump']` が真なら、RIFF ヘッダと各チャンク (ヘッダ・中身・詰め物) の元のバイト列を 16 進ダンプで添える |
| `getFormatName($formatTag)` | 形式タグの名前 (`PCM` など)。知らない値は `"Unknown WAVE_FORMAT"` |
| `parseChunk($bit, &$chunk)` | `parse()` の中で 1 チャンクを読む (IO_Bit の読み込み位置がチャンクの先頭にあること) |
| `dumpChunk($chunk, $opts = [])` | `dump()` の中で 1 チャンクの情報を表示する |
| `hexdumpChunk($bit, $chunk)` | `dump()` の中で 1 チャンクの元のバイト列を 16 進ダンプする (途中で切れたチャンクは入力の終わりまで) |
| `build($opts = [])` | `_wavChunks` から WAV を組み立てて文字列で返す。`ChunkSize` と RIFF ヘッダの大きさは計算し直す。fmt で parse が読まない残り (ADPCM の係数など) と詰め物の 1 バイトは元の入力から写す。書き戻せないもの (途中で切れたチャンク、`Data` の無いチャンク、4 バイトでない `ChunkID`、入力のチャンクより長くなる fmt のフィールド) は `Exception` |
| `buildChunk($idx, $chunk)` | `build()` の中で 1 チャンク (ヘッダ・中身・詰め物) を作る |
| `buildFmt($chunk)` | `build()` の中で fmt のフィールドを、チャンクにあるキーの分だけ書く |

## 定数

`getFormatName()` が名前を返す形式タグです。

| 定数 | 値 | 名前 |
|---|---|---|
| `WAVE_FORMAT_UNKNOWN` | 0x0000 | UNKNOWN |
| `WAVE_FORMAT_PCM` | 0x0001 | PCM |
| `WAVE_FORMAT_ADPCM` | 0x0002 | ADPCM (Microsoft ADPCM) |
| `WAVE_FORMAT_IEEE_FLOAT` | 0x0003 | IEEE_FLOAT |
| `WAVE_FORMAT_ALAW` | 0x0006 | ALAW |
| `WAVE_FORMAT_MULAW` | 0x0007 | MULAW |
| `WAVE_FORMAT_DRM` | 0x0009 | DRM |
| `WAVE_FORMAT_MPEGLAYER3` | 0x0055 | MPEGLAYER3 |
| `WAVE_FORMAT_SWF_ADPCM` | 0x5346 | SWF_ADPCM |
| `WAVE_FORMAT_EXTENSIBLE` | 0xFFFE | EXTENSIBLE |

## プロパティ

| 名前 | 内容 |
|---|---|
| `_wavdata` | `parse()` に渡したバイト列 (`dump()` の 16 進ダンプと `build()` が使う) |
| `_RIFFLength` | RIFF ヘッダの大きさ。`RIFF` が無いデータでは `false`、`parse()` 前は `null` |
| `_wavChunks` | チャンクの配列。キーは [[設計|Design]] の「データの持ち方」 |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/wavdump.php [-h] -f <file>` | `parse()` して `dump()` する。`-h` で 16 進ダンプを添える。先頭が WAVE でないと終了コード 1 |
| `sample/wavrebuild.php -f <file>` | `parse()` して `build()` した結果を標準出力に出す。`-f -` で標準入力から読む。例外のときはメッセージを標準エラーに出して終了コード 1 |
