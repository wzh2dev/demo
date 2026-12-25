# 32 harfbuzz 8.5.0

[harfbuzz-8.5.0.tar.xz](https://github.com/harfbuzz/harfbuzz/releases/download/8.5.0/harfbuzz-8.5.0.tar.xz)

依赖：cairo-1.16.0、pixman-0.42.2、fontconfig-2.15.0、freetype-2.13.3、libpng-1.6.47、zlib-1.3、glib-2.58.3、pcre-8.45（8 条 .pc 路径均必需）；gettext-0.22（LDFLAGS 必需）

```bash
export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/cairo-1.16.0/lib/pkgconfig:\
/cluster/pixman-0.42.2/lib/pkgconfig:\
/cluster/fontconfig-2.15.0/lib/pkgconfig:\
/cluster/freetype-2.13.3/lib/pkgconfig:\
/cluster/libpng-1.6.47/lib/pkgconfig:\
/cluster/zlib-1.3/lib/pkgconfig:\
/cluster/glib-2.58.3/lib/pkgconfig:\
/cluster/pcre-8.45/lib/pkgconfig

./configure --prefix=/cluster/harfbuzz-8.5.0 \
  LDFLAGS="-L/cluster/gettext-0.22/lib"
```
