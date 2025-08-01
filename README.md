# sloader: A simple bootloader for Raspberry Pi Pico

## ビルド方法 (FreeBSD の場合)

```
% cd path/to/sloader/
% mkdir build/ && cd build/
% cmake ../src -DCMAKE_TOOLCHAIN_FILE=../src/pico1_toolchain.cmake
% gmake
```

## 書き込み方法 (FreeBSD の場合)

Pico の BOOTSEL ボタンを押しながらパソコンに USB 接続し、次のコマンドを実行する
(picowrite.sh の実行には root 権限が必要)

```
% cd path/to/sloader/
# tools/picowrite.sh build/sloader.uf2
```
