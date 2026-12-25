https://github.com/fribidi/fribidi/releases/download/v1.0.16/fribidi-1.0.16.tar.xz

./configure --prefix=/cluster/fribidi-1.0.16


cd /cluster/fribidi-1.0.16

rm -rf /tmp/fribidi-stage
make install DESTDIR=/tmp/fribidi-stage

# 先确认暂存内容齐全
ls /tmp/fribidi-stage/cluster/fribidi-1.0.16/bin
ls /tmp/fribidi-stage/cluster/fribidi-1.0.16/lib/pkgconfig

# 合并回真实前缀
ditto /tmp/fribidi-stage/cluster/fribidi-1.0.16 /cluster/fribidi-1.0.16
rm -rf /tmp/fribidi-stage
