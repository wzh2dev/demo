# 25 fontconfig 2.15.0

[fontconfig-2.15.0.tar.gz](https://www.freedesktop.org/software/fontconfig/release/fontconfig-2.15.0.tar.gz)

依赖：freetype-2.13.3、expat-2.4.9（必需）；gperf（构建期，系统 3.0.3 可用）、python3（configure 强制）；gettext-0.22、libiconv-1.18（可选，NLS）

```bash
export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/freetype-2.13.3/lib/pkgconfig

PYTHON=/cluster/python3/bin/python3 \
./configure --prefix=/cluster/fontconfig-2.15.0 \
  --with-expat=/cluster/expat-2.4.9 \
  --with-libintl-prefix=/cluster/gettext-0.22

make
make install
```
