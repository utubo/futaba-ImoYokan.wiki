**現在コマンド見直し中**  

こんな感じでいけました(gitインストール済みの前提)
### 準備
```sh
mkdir ~/local/src/
```

### x264を入れる
```sh
cd ~/local/src/
git clone git://git.videolan.org/x264.git
cd x264/
bash ./configure --enable-static --enable-shared --disable-opencl --disable-asm --prefix=$HOME/local
gmake
gmake install
```
※x264のconfigureの1行目が`#/bin/bash`でさくらの設定と違うので`bash`コマンドで実行してあげる


### FFmpegを入れる
```sh
cd ~/local/src/
git clone https://github.com/FFmpeg/FFmpeg.git
cd FFmpeg
mkdir ~/tmp/ffmpeg
export TMPDIR=~/tmp/ffmpeg
# `${HOME}/local/lib`にインストールしたx264を使う設定
export PKG_CONFIG_PATH="${HOME}/local/lib/pkgconfig"
export FFMPEG_CFLAGS="$FFMPEG_CFLAGS -I${HOME}/local/include"
export FFMPEG_LDFLAGS="$FFMPEG_LDFLAGS -L${HOME}/local/lib"
# ↓ 5分くらいかかる(gccが古いって警告でるから見直したほうがいいかも…)
./configure --disable-doc --disable-debug --enable-small --disable-x86asm \
  --enable-gpl \
  --enable-libx264 \
  --enable-nonfree \
  --enable-static \
  --pkg-config-flags=--static \
  --extra-libs=-static \
  --extra-cflags=--static \
  --prefix=$HOME/local
# ↓ 15分くらいかかる
gmake -j16 all
# ↓即完了
install ffmpeg ~/bin/
install ffprobe ~/bin/
```
※インストール後は`~/tmp/ffmpeg`は削除しちゃっていいかも  
自分はほっといてるけど  
※`objdump -p ~/bin/ffmpeg`すると、x264がデフォルトで`/usr/lib`を見ているのがわかる  
これを`--extra-ldflags`オプションで`${HOME}/local/lib`に置き換えて上げる
