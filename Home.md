# 紹介

IO_WAV は、RIFF/WAVE (.wav) のチャンク構造を読んでダンプする PHP ライブラリです。
チャンクの並びと fmt チャンクの中身を配列に読み込み (`parse()`)、表示します (`dump()`)。音のデータ (data チャンク) はバイト列のまま持ち、デコードはしません。書き出し (`build()`) は実装されていません。初期の試作です。
バイト単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。

yoya/io_wav は Packagist に登録されていないので、Composer ではリポジトリを指定してから入れます。

```
% composer config repositories.io_wav vcs https://github.com/yoya/IO_WAV
% composer require yoya/io_wav
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_WAV.git
% php -d include_path=.:IO_Bit:IO_WAV IO_WAV/sample/wavdump.php -f input.wav
```

## できること

- チャンクの並びを読む。どのチャンクも ID・大きさ・ファイル中の位置を持ち、大きさが奇数のチャンクの後ろの詰め物は読み飛ばす
- fmt チャンクを値に直す。長さ 14 (WAVEFORMAT)、16 (PCMWAVEFORMAT)、18 (WAVEFORMATEX)、40 (WAVEFORMATEXTENSIBLE) と ADPCM の拡張部分 (`SamplesPerBlock`, `NumCoef`)
- 形式タグの名前を引く (`getFormatName()`。PCM, ADPCM, IEEE_FLOAT, ALAW, MULAW, MPEGLAYER3, EXTENSIBLE など)
- 構造のダンプ (`sample/wavdump.php`)
- 先頭が `RIFF` でなく、いきなり `WAVE` で始まるデータも読む

## できないこと

- 書き出し (`build()` は呼べるが、警告が出るだけで何も出力しない)
- 音のデコード、`LIST` や `fact` の中身の解釈 (`Data` にバイト列のまま入るので、自分で読むことはできる。[[利用方|Usage]] に例)
- RF64、大きさが 0xFFFFFFFF のまま書かれたストリーム向けの WAV

ほかの制限は [[設計|Design]] の「既知の制限」にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_WAV/wiki/Design) | クラスの構成、`_wavChunks` の形、parse の流れ、fmt の長さによる読み分け、エラーの扱い、既知の制限 |
| [利用方](https://github.com/yoya/IO_WAV/wiki/Usage) | 形式と長さを調べる・サンプルを取り出す・LIST INFO を読むコード例 |
| [機能](https://github.com/yoya/IO_WAV/wiki/API) | 公開メソッド・定数・プロパティの一覧 |
| [WAV 形式](https://github.com/yoya/IO_WAV/wiki/Format) | WAV の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki) | 同じ RIFF の形式 |
| [IO_WebP](https://github.com/yoya/IO_WebP/wiki) | 同じ RIFF の形式 |

ほかの音声の形式: [IO_MIDI](https://github.com/yoya/IO_MIDI/wiki), [IO_MFi](https://github.com/yoya/IO_MFi/wiki), [IO_SMAF](https://github.com/yoya/IO_SMAF/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。`tests/data/` の合成 WAV (`tests/data/make.php` で作り直せる) を使い、失敗すると終了コード 1 を返します。
