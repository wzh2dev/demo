# 20 flex 2.6.4

[flex-2.6.4.tar.gz](https://github.com/westes/flex/releases/download/v2.6.4/flex-2.6.4.tar.gz)

依赖：无（cc/make/m4 均系统自带）；gettext-0.22（可选，NLS）

```bash
PATH=/cluster/flex-2.6.4/bin:$PATH \
./configure \
  --prefix=/cluster/flex-2.6.4 \
  --with-libintl-prefix=/cluster/gettext-0.22 \
  --enable-shared --disable-static

make
make install
```

> 注：flex 是词法分析器生成器，只在构建期使用。本身只依赖 libSystem，开启 NLS 后才多一个 libintl，间接依赖 `/cluster/libiconv-1.18/lib/libiconv.2.dylib`（`otool -L` 不展开，属正常）。`--with-libiconv-prefix` 对它多余，已去掉。
