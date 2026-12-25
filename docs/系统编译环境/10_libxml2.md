# 10 libxml2 2.9.14

[libxml2-2.9.14.tar.xz](https://download.gnome.org/sources/libxml2/2.9/libxml2-2.9.14.tar.xz)

依赖：libiconv-1.18、zlib-1.3（均必需）

```bash
./configure --prefix=/cluster/libxml2-2.9.14 \
  --with-iconv=/cluster/libiconv-1.18 \
  --with-zlib=/cluster/zlib-1.3

make && make install
```
