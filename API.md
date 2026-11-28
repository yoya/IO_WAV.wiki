[[Home]] > [[機能|API]]

# 機能

公開メソッド・定数・プロパティの一覧です。`_wavChunks` の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## メソッド

| メソッド | 内容 |
|---|---|
| `parse($wavdata)` | WAV のデータを読み、`_wavdata`, `_RIFFLength`, `_wavChunks` に入れる。先頭が WAVE でないと `Exception` |
| `dump($opts = [])` | 構造を標準出力に表示する。`hexdump` を受け取るが出力は変わらない |
| `getFormatName($formatTag)` | 形式タグの名前 (`PCM` など)。知らない値は `"Unknown WAVE_FORMAT"` |
| `parseChunk($bit, &$chunk)` | `parse()` の中で 1 チャンクを読む (IO_Bit の読み込み位置がチャンクの先頭にあること) |
| `dumpChunk($chunk, $opts = [])` | `dump()` の中で 1 チャンクを表示する (`$opts['hexdump']` を必ず渡す) |
| `build($opts = [])` | 実装されていない。呼ぶと警告が出て、何も出力しない |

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
| `_wavdata` | `parse()` に渡したバイト列 |
| `_RIFFLength` | RIFF ヘッダの大きさ。`RIFF` が無いデータでは `false`、`parse()` 前は `null` |
| `_wavChunks` | チャンクの配列。キーは [[設計|Design]] の「データの持ち方」 |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/wavdump.php -f <file>` | `parse()` して `dump()` する。`-h` は受け付けるが出力は変わらない。先頭が WAVE でないと終了コード 1 |
