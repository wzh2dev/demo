# 23 freetype 2.13.3

[freetype-2.13.3.tar.gz](https://download.savannah.gnu.org/releases/freetype/freetype-2.13.3.tar.gz)

依赖：zlib-1.3（必需，须 pkg-config 可找到）；bzip2-1.0.8、libpng-1.6.47（可选）

```bash
export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/libpng-1.6.47/lib/pkgconfig:/cluster/zlib-1.3/lib/pkgconfig

./configure --prefix=/cluster/freetype-2.13.3 \
  BZIP2_CFLAGS="-I/cluster/bzip2-1.0.8/include" \
  BZIP2_LIBS="-L/cluster/bzip2-1.0.8/lib -lbz2"

make
make install
```

> 注：`make install` 曾报 `install: /cluster/freetype-2.13.3/include/ft2build.h: No such file or directory`（Error 71）。先从源码包恢复该头文件，再装到暂存目录后合并：

```bash
mkdir -p /tmp/ftrestore
tar -xzf /cluster/freetype-2.13.3.tar.gz -C /tmp/ftrestore freetype-2.13.3/include/ft2build.h
cp /tmp/ftrestore/freetype-2.13.3/include/ft2build.h /cluster/freetype-2.13.3/include/
rm -rf /tmp/ftrestore

cd /cluster/freetype-2.13.3
make install DESTDIR=/tmp/freetype-stage
ditto /tmp/freetype-stage/cluster/freetype-2.13.3 /cluster/freetype-2.13.3
rm -rf /tmp/freetype-stage
```
