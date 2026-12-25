# 15 libpng 1.6.47

[libpng-1.6.47.tar.gz](https://sourceforge.net/projects/libpng/files/libpng16/1.6.47/libpng-1.6.47.tar.gz)

依赖：zlib-1.3（必需）

```bash
./configure --prefix=/cluster/libpng-1.6.47 \
  CPPFLAGS="-I/cluster/zlib-1.3/include" \
  LDFLAGS="-L/cluster/zlib-1.3/lib"

make && make install
```
