# 12 apr-util 1.6.6

TODO：下载地址待补

依赖：apr-1.7.6、expat-2.4.9（必需）；libiconv-1.18（可选，apr_xlate）

```bash
./configure \
  --prefix=/cluster/apr-util-1.6.6 \
  --with-apr=/cluster/apr-1.7.6 \
  --with-crypto \
  --with-openssl=/cluster/openssl-1.1.1 \
  --with-sqlite3=/cluster/sqlite-3.54.1 \
  --with-expat=/cluster/expat-2.4.9 \
  --with-iconv=/cluster/libiconv-1.18

make
make install
```
