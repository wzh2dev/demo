export PATH=/cluster/pkg-config-0.29.2/bin:/cluster/glib-2.58.3/bin:$PATH
export PKG_CONFIG_PATH=/cluster/glib-2.58.3/lib/pkgconfig:\
/cluster/pcre-8.45/lib/pkgconfig:\
/cluster/harfbuzz-8.5.0/lib/pkgconfig:\
/cluster/cairo-1.16.0/lib/pkgconfig:\
/cluster/pixman-0.42.2/lib/pkgconfig:\
/cluster/fontconfig-2.15.0/lib/pkgconfig:\
/cluster/freetype-2.13.3/lib/pkgconfig:\
/cluster/libpng-1.6.47/lib/pkgconfig:\
/cluster/zlib-1.3/lib/pkgconfig:\
/cluster/fribidi-1.0.16/lib/pkgconfig

./configure --prefix=/cluster/pango-1.42.4 \
  LDFLAGS="-L/cluster/gettext-0.22/lib"

make -j4
make install
