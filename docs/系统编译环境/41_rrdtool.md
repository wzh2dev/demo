https://oss.oetiker.ch/rrdtool/pub/rrdtool-1.7.2.tar.gz

export PATH=/cluster/pkg-config-0.29.2/bin:/cluster/gettext-0.22/bin:$PATH
export PKG_CONFIG_PATH=/cluster/pango-1.42.4/lib/pkgconfig:\
/cluster/harfbuzz-8.5.0/lib/pkgconfig:\
/cluster/cairo-1.16.0/lib/pkgconfig:\
/cluster/pixman-0.42.2/lib/pkgconfig:\
/cluster/fontconfig-2.15.0/lib/pkgconfig:\
/cluster/freetype-2.13.3/lib/pkgconfig:\
/cluster/libpng-1.6.47/lib/pkgconfig:\
/cluster/zlib-1.3/lib/pkgconfig:\
/cluster/glib-2.58.3/lib/pkgconfig:\
/cluster/pcre-8.45/lib/pkgconfig:\
/cluster/fribidi-1.0.16/lib/pkgconfig:\
/cluster/libxml2-2.9.14/lib/pkgconfig

./configure --prefix=/cluster/rrdtool-1.7.2 \
  --disable-perl \
  --disable-python \
  LDFLAGS="-L/cluster/gettext-0.22/lib"

make
make install
