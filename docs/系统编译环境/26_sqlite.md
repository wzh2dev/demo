./configure --prefix=/cluster/sqlite-3.54.1 \
  --all \
  --with-readline-cflags="-I/cluster/readline-8.3/include" \
  LDFLAGS="-L/cluster/zlib-1.3/lib -L/cluster/readline-8.3/lib -L/cluster/ncurses-6.3/lib"
