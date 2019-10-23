こんな感じでいけました(gitインストール済みの前提)
```sh
mkdir ~/local/src/
cd ~/local/src/
git clone https://github.com/FFmpeg/FFmpeg.git
cd FFmpeg
mkdir ~/tmp/ffmpeg
export TMPDIR=~/tmp/ffmpeg
# ↓ 5分くらいかかる
./configure --disable-doc --disable-debug --enable-small --disable-x86asm --prefix=$HOME/local
# ↓ 15分くらいかかる
gmake -j16 all
install ffmpeg ~/bin/
install ffprobe ~/bin/
```

インストール後は```~/tmp/ffmpeg```は削除しちゃっていいかも  
自分はほっといてるけど
