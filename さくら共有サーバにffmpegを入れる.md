こんな感じでいけました

## ちゅうい
- gitインストール済みの前提
- gccが古いのでmp4のサムネが取れない…気合でバージョンアップしないとだめ  
(自分は綺麗にインストールできなかったので手順はググってください…)

## 手順
zshです
```bash
mkdir ~/local/src/
cd ~/local/src/
git clone https://github.com/FFmpeg/FFmpeg.git
cd FFmpeg
mkdir ~/tmp/ffmpeg
export TMPDIR=~/tmp/ffmpeg
# ↓ 5分くらいかかる(gccが古いって警告でるから見直したほうがいいかも…)
./configure --disable-doc --disable-debug --enable-small --disable-x86asm --prefix=$HOME/local
# ↓ 15分くらいかかる
gmake -j16 all
# ↓即完了(~/bin/でも~/local/binでも自分の環境にあわせて)
install ffmpeg ~/bin/
install ffprobe ~/bin/
```
- インストール後は`~/tmp/ffmpeg`は削除しちゃっていいかも  
自分はほっといてるけど  


<!--
x264を入れてみたときの手順
### x264を入れる
```sh
mkdir ~/local/src/
cd ~/local/src/
git clone git://git.videolan.org/x264.git
cd x264/
bash ./configure --enable-static --enable-shared --disable-opencl --disable-asm --prefix=$HOME/local
gmake
gmake install
```
- x264のconfigureの1行目が`#/bin/bash`でさくらの設定と違うので`bash`コマンドで実行してあげる

x264を入れる場合のコマンド
# `${HOME}/local/lib`にインストールしたx264を使う設定
export PKG_CONFIG_PATH="${HOME}/local/lib/pkgconfig"
export FFMPEG_CFLAGS="$FFMPEG_CFLAGS -I${HOME}/local/include"
export FFMPEG_LDFLAGS="$FFMPEG_LDFLAGS -L${HOME}/local/lib"
./configureにつけるオプション
  --enable-gpl \
  --enable-libx264 \
  --enable-nonfree \
  --enable-static \
  --pkg-config-flags=--static \
  --extra-libs=-static \
  --extra-cflags=--static \
-->
