readline8.3

./configure --prefix=/cluster/readline-8.3 \
  --with-curses \
  CPPFLAGS="-I/cluster/ncurses-6.3/include" \
  LDFLAGS="-L/cluster/ncurses-6.3/lib"

make -j4
make install
