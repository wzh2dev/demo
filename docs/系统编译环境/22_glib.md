# 22 glib 2.58.3

[glib-2.58.3.tar.xz](https://download.gnome.org/sources/glib/2.58/glib-2.58.3.tar.xz)

依赖：gettext-0.22（必需，libintl + msgfmt）、pcre-8.45、zlib-1.3、系统 libffi（无 .pc）、python3；libiconv-1.18（可选）；2.58.3 另需 autoconf/automake/libtool

```bash
export PATH=/cluster/autoconf-2.69/bin:/cluster/automake-1.16.5/bin:/cluster/libtool-2.4.6/bin:$PATH
export ACLOCAL_PATH=/cluster/libtool-2.4.6/share/aclocal:/cluster/pkg-config-0.29.2/share/aclocal
NOCONFIGURE=1 ./autogen.sh

export PATH=/cluster/gettext-0.22/bin:/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/libffi-3.5.2/lib/pkgconfig:/cluster/pcre-8.45/lib/pkgconfig:/cluster/zlib-1.3/lib/pkgconfig
export CPPFLAGS="-I/cluster/gettext-0.22/include -I/cluster/libiconv-1.18/include"
export LDFLAGS="-L/cluster/gettext-0.22/lib -L/cluster/libiconv-1.18/lib"
./configure --prefix=/cluster/glib-2.58.3 \
  ac_cv_lib_intl_bindtextdomain=yes \
  ac_cv_lib_intl_ngettext=yes \
  ac_cv_lib_intl_dgettext=yes
```
