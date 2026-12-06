[[Home]] > [[利用方|Usage]]

# 利用方

メソッドの一覧は [[機能|API]]、`_wavChunks` の形は [[設計|Design]] にあります。
下の例はどれも `tests/data/pcm16.wav` (テストで使う合成データ。PCM 2ch 44100Hz 16bit、LIST INFO と大きさが奇数の JUNK チャンク付き) で動かした結果です。

## 構造を表示する

```
% php sample/wavdump.php -f tests/data/pcm16.wav
RIFF container Length:128
WAVE Chunks(count:4)
Chunk[0] ID:fmt  Size:16
    FormatTag:1(PCM) Channels:2 SamplesPerSec:44100
    AvgBytesPerSec:176400 BlockAlign:4 BitsPerSample:16
Chunk[1] ID:LIST Size:32
    Data(size:32)
Chunk[2] ID:JUNK Size:3
    Data(size:3)
Chunk[3] ID:data Size:40
    Data(size:40)
```

先頭が `WAVE` でないと、メッセージを標準エラーに出して終了コード 1 で終わります。

`-h` を付けると、RIFF ヘッダと各チャンク (チャンクヘッダ・中身・詰め物の 1 バイト) の元のバイト列を、それぞれの情報の後に 16 進ダンプで出します (`dump(['hexdump' => true])` と同じ)。

```
% php sample/wavdump.php -h -f tests/data/pcm16.wav
RIFF container Length:128
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  52 49 46 46 80 00 00 00  57 41 56 45              RIFF    WAVE
WAVE Chunks(count:4)
Chunk[0] ID:fmt  Size:16
    FormatTag:1(PCM) Channels:2 SamplesPerSec:44100
    AvgBytesPerSec:176400 BlockAlign:4 BitsPerSample:16
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000                                       66 6d 74 20              fmt 
0x00000010  10 00 00 00 01 00 02 00  44 ac 00 00 10 b1 02 00          D       
0x00000020  04 00 10 00                                           
Chunk[1] ID:LIST Size:32
(略)
```

## 形式と長さを調べる

fmt と data のチャンクを探し、フレーム数 (data の大きさ ÷ BlockAlign) と秒数を出します。

```php
require_once 'IO/WAV.php';

$wav = new IO_WAV();
$wav->parse(file_get_contents('input.wav'));
$fmt = null;
$data = null;
foreach ($wav->_wavChunks as $chunk) {
    if ($chunk['ChunkID'] === 'fmt ') {
        $fmt = $chunk;
    } else if ($chunk['ChunkID'] === 'data' && isset($chunk['Data'])) {
        $data = $chunk['Data'];   // 途中で切れたファイルでは Data が無い
    }
}
$frames = (int) (strlen($data) / $fmt['BlockAlign']);
printf("%s %dch %dHz %dbit, %d frames, %.6f sec\n",
       $wav->getFormatName($fmt['FormatTag']), $fmt['Channels'],
       $fmt['SamplesPerSec'], $fmt['BitsPerSample'],
       $frames, $frames / $fmt['SamplesPerSec']);
```

```
PCM 2ch 44100Hz 16bit, 10 frames, 0.000227 sec
```

fmt の長さが 14 (WAVEFORMAT) のファイルには `BitsPerSample` がありません。`isset()` で確かめてから使ってください。

## 16 ビット PCM のサンプルを取り出す

`Data` はファイルのバイト列そのままです。16 ビット PCM はリトルエンディアンの符号付き整数で、2ch ならチャンネルが交互 (L, R, L, R, ...) に並びます。

```php
if ($fmt['FormatTag'] === IO_WAV::WAVE_FORMAT_PCM && $fmt['BitsPerSample'] === 16) {
    $samples = array_values(unpack('v*', $data));
    foreach ($samples as $i => $s) {
        if ($s >= 0x8000) {
            $samples[$i] = $s - 0x10000;   // 符号付きに直す
        }
    }
    echo "first frame: ", implode(", ", array_slice($samples, 0, $fmt['Channels'])), "\n";
}
```

```
first frame: 0, 0
```

8 ビット PCM は符号無し (128 が無音)、`WAVE_FORMAT_EXTENSIBLE` のときは本当の形式が `SubFormat` (GUID の先頭 2 バイトが形式タグ) にあります。詳しくは [[WAV 形式|Format]] の「サンプルの並び」と「fmt チャンクの 3 つの長さ」にあります。

## LIST INFO を読む

IO_WAV は LIST の中身を解釈しないので、`Data` を IO_Bit で読みます。`INFO` の後ろに、ID (4 文字)・大きさ (UI32LE)・文字列 のサブチャンクが並びます。

```php
foreach ($wav->_wavChunks as $chunk) {
    if ($chunk['ChunkID'] !== 'LIST' || substr($chunk['Data'], 0, 4) !== 'INFO') {
        continue;
    }
    $bit = new IO_Bit();
    $bit->input($chunk['Data']);
    $bit->incrementOffset(4, 0);                  // "INFO"
    while ($bit->hasNextData(8)) {
        $id = $bit->getData(4);
        $size = $bit->getUI32LE();
        $text = $bit->getData($size);
        if ($size % 2) {
            $bit->incrementOffset(1, 0);          // 詰め物
        }
        echo "$id: ", rtrim($text, "\0"), "\n";
    }
}
```

```
INAM: test
ISFT: make
```

## チャンクの位置を使う

各チャンクの `_chunkOffset` はファイル先頭からの位置 (チャンクヘッダの先頭) です。中身はその 8 バイト後ろから `ChunkSize` バイトなので、元のファイルから直接切り出すこともできます。

```php
foreach ($wav->_wavChunks as $chunk) {
    printf("%s at %d (+8), %d bytes\n", $chunk['ChunkID'], $chunk['_chunkOffset'], $chunk['ChunkSize']);
}
```

```
fmt  at 12 (+8), 16 bytes
LIST at 36 (+8), 32 bytes
JUNK at 76 (+8), 3 bytes
data at 88 (+8), 40 bytes
```

## 書き換えて書き出す

`_wavChunks` の値を書き換えて `build()` を呼ぶと、WAV のバイト列が返ります。`ChunkSize` と RIFF ヘッダの大きさは書いた中身から計算し直すので、自分で合わせる必要はありません。下は周波数を半分にし (サンプルはそのままなので、再生が半分の速さになる)、JUNK チャンクを取り除く例です。

```php
require_once 'IO/WAV.php';

$wav = new IO_WAV();
$wav->parse(file_get_contents('tests/data/pcm16.wav'));
foreach ($wav->_wavChunks as $idx => $chunk) {
    if ($chunk['ChunkID'] === 'fmt ') {
        $wav->_wavChunks[$idx]['SamplesPerSec'] = 22050;
        $wav->_wavChunks[$idx]['AvgBytesPerSec'] = 22050 * $chunk['BlockAlign'];
    } else if ($chunk['ChunkID'] === 'JUNK') {
        unset($wav->_wavChunks[$idx]);   // チャンクを取り除く
    }
}
file_put_contents('output.wav', $wav->build());
```

```
% php sample/wavdump.php -f output.wav
RIFF container Length:116
WAVE Chunks(count:3)
Chunk[0] ID:fmt  Size:16
    FormatTag:1(PCM) Channels:2 SamplesPerSec:22050
    AvgBytesPerSec:88200 BlockAlign:4 BitsPerSample:16
Chunk[1] ID:LIST Size:32
    Data(size:32)
Chunk[2] ID:data Size:40
    Data(size:40)
```

チャンクを足すときは `ChunkID` と `Data` だけの配列を `_wavChunks` に加えます。何も変えずに書き出すと元と同じバイト列になります。`sample/wavrebuild.php` はそれをするサンプルです (`-f -` で標準入力から読む)。

```
% php sample/wavrebuild.php -f tests/data/pcm16.wav > out.wav
% cmp tests/data/pcm16.wav out.wav && echo same
same
```
