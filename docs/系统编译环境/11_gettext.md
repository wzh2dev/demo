# 11 gettext 0.22

[gettext-0.22.tar.gz](https://ftp.gnu.org/pub/gnu/gettext/gettext-0.22.tar.gz)

依赖：ncurses-6.3、libiconv-1.18、libxml2-2.9.14；bzip2-1.0.8（autopoint 解包）；git/tar/gzip（系统自带）

> 注：需先编好 ncurses，且构建时不要让它看到 libintl。

```bash
export PATH=/cluster/bzip2-1.0.8/bin:$PATH

/cluster/gettext-0.22/configure \
  --prefix=/cluster/gettext-0.22 \
  --with-libiconv-prefix=/cluster/libiconv-1.18 \
  --with-libncurses-prefix=/cluster/ncurses-6.3 \
  --with-libxml2-prefix=/cluster/libxml2-2.9.14

make
make install
```
