rm -rf /tmp/wget-1.21.4
tar -xzf /cluster/wget-1.21.4.tar.gz -C /tmp
cd /tmp/wget-1.21.4

export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/openssl-1.1.1/lib/pkgconfig:/cluster/zlib-1.3/lib/pkgconfig:/cluster/pcre-8.45/lib/pkgconfig

./configure --prefix=/cluster/wget-1.21.4 \
  --with-ssl=openssl \
  --with-libssl-prefix=/cluster/openssl-1.1.1 \
  --with-libiconv-prefix=/cluster/libiconv-1.18 \
  CPPFLAGS="-I/cluster/gettext-0.22/include" \
  LDFLAGS="-L/cluster/gettext-0.22/lib"

make
make install
