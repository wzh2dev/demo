# 24 pixman 0.42.2

[pixman-0.42.2.tar.gz](https://www.cairographics.org/releases/pixman-0.42.2.tar.gz)

依赖：无必需（核心库仅 libSystem）；libpng-1.6.47（仅测试程序）

```bash
export PATH=/cluster/pkg-config-0.29.2/bin:$PATH
export PKG_CONFIG_PATH=/cluster/libpng-1.6.47/lib/pkgconfig
./configure --prefix=/cluster/pixman-0.42.2
```
make
make check          # 会用到 libpng，顺便验证 PNG 读写
make install
