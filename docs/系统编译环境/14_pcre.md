# 14 pcre 8.45

TODO：下载地址待补

依赖：无必需；zlib-1.3、bzip2-1.0.8（可选，仅 pcregrep --gz/--bz2）

```bash
CPPFLAGS="-I/cluster/bzip2-1.0.8/include -I/cluster/zlib-1.3/include" \
LDFLAGS="-L/cluster/bzip2-1.0.8/lib -L/cluster/zlib-1.3/lib" \
./configure --prefix=/cluster/pcre-8.45 \
  --enable-unicode-properties \
  --enable-pcregrep-libz \
  --enable-pcregrep-libbz2

make
make install
```
