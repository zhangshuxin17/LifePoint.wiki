https://packages.ubuntu.com/xenial/

编译GDB参数

#!/bin/bash

export CC=aarch64-linux-gnu-gcc

../gdb-8.0/configure --prefix=`pwd` \
    --host=aarch64-linux-gnu \
    --target=aarch64-linux-gnu

make -j8
make install