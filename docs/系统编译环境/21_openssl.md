./config \
  --prefix=/cluster/openssl-1.1.1w \
  shared zlib \
  --with-zlib-include=/cluster/zlib-1.3/include \
  -L/cluster/zlib-1.3/lib


make install DESTDIR=/tmp/sslstage
ditto /tmp/sslstage/cluster/openssl-1.1.1 /cluster/openssl-1.1.1
rm -rf /tmp/sslstage
