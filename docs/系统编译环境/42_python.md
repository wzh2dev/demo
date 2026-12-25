rm -rf /cluster/python-2.7.18
tar -zxvf Python-2.7.18.tgz
mv Python-2.7.18 python-2.7.18
cd /cluster/python-2.7.18

./configure --prefix=/cluster/python-2.7.18 \
  --disable-toolbox-glue \
  --with-ensurepip=install \
  CFLAGS="-I/cluster/openssl-1.1.1/include \
          -I/cluster/zlib-1.3/include \
          -I/cluster/bzip2/include \
          -I/cluster/ncurses-6.3/include \
          -I/cluster/ncurses-6.3/include/ncurses \
          -I/cluster/sqlite-3.54.1/include \
          -I/cluster/readline-8.3/include" \
  LDFLAGS="-L/cluster/openssl-1.1.1/lib \
           -L/cluster/zlib-1.3/lib \
           -L/cluster/bzip2/lib \
           -L/cluster/ncurses-6.3/lib \
           -L/cluster/sqlite-3.54.1/lib \
           -L/cluster/readline-8.3/lib"



ac_cv_lib_intl_textdomain=yes \
ac_cv_search_bind_textdomain_codeset="-lintl" \
./configure --prefix=/cluster/python-2.7.18 \
  --disable-toolbox-glue \
  --with-ensurepip=install \
  CFLAGS="-I/cluster/gettext-0.22/include \
          -I/cluster/openssl-1.1.1/include \
          -I/cluster/zlib-1.3/include \
          -I/cluster/bzip2/include \
          -I/cluster/ncurses-6.3/include \
          -I/cluster/ncurses-6.3/include/ncurses \
          -I/cluster/sqlite-3.54.1/include \
          -I/cluster/readline-8.3/include" \
  LDFLAGS="-L/cluster/gettext-0.22/lib \
           -L/cluster/openssl-1.1.1/lib \
           -L/cluster/zlib-1.3/lib \
           -L/cluster/bzip2/lib \
           -L/cluster/ncurses-6.3/lib \
           -L/cluster/sqlite-3.54.1/lib \
           -L/cluster/readline-8.3/lib"

make
make install
