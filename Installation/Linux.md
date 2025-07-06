## Linux编译源码
&emsp;&emsp;将litchi仓库clone到本地。

```shell
git clone git@github.com:onlycalm/litchi.git
```

&emsp;&emsp;拉取子仓库。

```shell
git submodule update --init --depth 1
```

&emsp;&emsp;在工程根目录执行以下指令构建并编译。

```
mkdir build
cd build
cmake ..
make debug # 另make release
```

&emsp;&emsp;编译成功后执行指令运行可执行文件。

```shell
./litchi
```
