Welcome to the brogue-translate wiki!

# メモ
## ビルド方法
http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20190524.exe からMSYS2をダウンロード。
MINGW32モードで起動して下記を実行。

```
$ mingw-w64-i686-gcc
$ pacman -S mingw-w64-i686-gcc
$ cd Brogue\ Source/
$ make
```