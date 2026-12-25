# 21 libconfuse 3.3

[confuse-3.3.tar.gz](https://github.com/libconfuse/libconfuse/releases/download/v3.3/confuse-3.3.tar.gz)

依赖：无必需（cc/make）；gettext-0.22（可选，NLS）；tarball 构建不需要 flex/bison

```bash
./configure --prefix=/cluster/confuse-3.3 \
  --with-libintl-prefix=/cluster/gettext-0.22

make
make install
```

> 注：libconfuse 的配置语法解析器由 flex 生成。
