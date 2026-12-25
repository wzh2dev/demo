# 31 cairo 1.16.0

[cairo-1.16.0.tar.xz](https://cairographics.org/releases/cairo-1.16.0.tar.xz)

依赖：pixman-0.42.2、fontconfig-2.15.0、freetype-2.13.3、libpng-1.6.47、zlib-1.3（必需）；glib-2.58.3（可选，--enable-gobject）；gettext-0.22（间接，-lintl）

```bash
export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/pixman-0.42.2/lib/pkgconfig:\
/cluster/fontconfig-2.15.0/lib/pkgconfig:\
/cluster/freetype-2.13.3/lib/pkgconfig:\
/cluster/libpng-1.6.47/lib/pkgconfig:\
/cluster/zlib-1.3/lib/pkgconfig:\
/cluster/glib-2.58.3/lib/pkgconfig:\
/cluster/pcre-8.45/lib/pkgconfig

./configure --prefix=/cluster/cairo-1.16.0 \
--disable-xlib \
--disable-xcb \
--enable-xml

make
make install
```
