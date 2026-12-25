# 02 ncurses 6.3

[ncurses-6.3.tar.gz](https://ftp.gnu.org/gnu/ncurses/ncurses-6.3.tar.gz)

依赖：无（仅 libSystem；构建时不得探测到 libintl，NLS 可选但此处刻意关闭）

```bash
./configure --prefix=/cluster/ncurses-6.3 --with-shared
```

> 注：默认不生成动态库，需加 `--with-shared`。`make install` 会因源码树与安装目录是同一路径报 `install: ... are the same file`（Error 64），改用暂存目录再合并：

```bash
make install DESTDIR=/tmp/ncurses-stage
ditto /tmp/ncurses-stage/cluster/ncurses-6.3 /cluster/ncurses-6.3
rm -rf /tmp/ncurses-stage
ls -l /cluster/ncurses-6.3/lib/libncurses*.dylib
otool -L /cluster/ncurses-6.3/lib/libncursesw.6.dylib
```
