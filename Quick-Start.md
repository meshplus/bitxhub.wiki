# Quick Start
#work/bitxhub

我们提供了脚本来快速启动Fabric应用链，跨链网关和中继链。

在开始之前你至少需要准备两台机器来部署应用链。

## 部署Fabric网络

在运行跨链网络之前，必要的软件如Golang和Docker可以根据官网自行安装。确保 $GAPTH， $GOBIN等环境变量已经正确设置。

以上的软件依赖安装之后，我们提供了脚本来安装启动一个简单的Fabric网络。

下载部署fabric网络脚本（ffn.sh）：

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/ffn.sh
```

启动fabric网络：

**注意：**脚本运行过程中按照提示进行确认即可。

```shell
bash ffn.sh down // 如果本地已经有Fabric网络运行，需要先关闭，如果没有可以不运行该命令
bash ffn.sh up
```

**注意：**命令执行完，会在当前目录生成一个`crypto-config`文件夹，后面的`chaincode.sh`和 `fabric_pier.sh`需要在执行目录下存在`crypto-config`。


## 部署跨链合约
下载操作`chaincode`的脚本（chaincode.sh）：

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/chaincode.sh
```

拷贝`crypto-config`到当前目录，执行以下命令：

```shell
// <fabric_ip>：指定fabric所在的服务器ip，默认是localhost
bash chaincode.sh install <fabric_ip>
```

该命令会在指定fabric网络中部署`broker`, `transfer` 和`data_swapper`三个`chaincode`

部署完成后，通过以下命令检查是否部署成功：

```shell
// 上一步的脚本默认初始化了一个有1000余额的账号Alice（transfer chaincode）
// <fabric_ip>：指定fabric所在的服务器ip，默认是localhost
bash chaincode.sh get_balance <fabric_ip>
```

# 启动BitXHub
BitXHub依赖于[golang](https://golang.org/) 和[tmux](https://github.com/tmux/tmux/wiki)，需要提前进行安装。

使用下面的命令克隆项目：

```shell
git clone git@github.com:meshplus/bitxhub.git
```

BitXHub还依赖于一些小工具，使用下面的命令进行安装：

```shell
cd bitxhub
bash scripts/prepare.sh 
```

最后，运行下面的命令即可运行一个四节点的BitXHub中继链：

```shell
make cluster
```

**注意：**`make cluster`启动会使用`tmux`进行分屏，所以在命令执行过程中，最好不要进行终端切换。

# 启动跨链网关

下载相关的脚本（fabric_pier.sh）：

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/fabric_pir.sh
```

拷贝`crypto-config`到当前目录，执行以下命令即可启动跨链网关：

```shell
// <bitxhub_addr>: 中继链GRPC地址，默认为localhost:60011
// <fabric_ip>: fabric的ip地址，默认为localhost
// <pprof_port>: pprof端口，默认为44555
bash fabric_pier.sh start <bitxhub_addr> <fabric_ip> <pprof_port>
```

在该目录下通过以下命令可以得到该跨链网关对应应用链的ID：

```shell
bash fabric_pier.sh id
```

**注意：**后面跨链交易命令需要该值

# 跨链转账
使用**部署跨链合约**章节中下载的`chaincode.sh`进行相关`chaincode`调用。

1. 查询Alice余额

```shell
// <fabric_ip>：指定fabric所在的服务器ip，默认是localhost
bash chaincode.sh get_balance <fabric_ip>
```

2. 发送一笔跨链转账

下面的命令会将Alice的一块钱转移到另一条链：

```shell
// <fabric_ip>: 指定fabric所在的服务器ip，默认是localhost
// <target_appchain_id> 目的应用链ID（跨链网关部署章节中已经获得该值）
bash chaincode.sh interchain_transfer <fabric_ip> <target_appchain_id>
```
3. 查询余额

分别在两条链上查询Alice余额：

```shell
bash chaincode.sh get_balance <fabric_ip>
```

**注意：** chaincode.sh调用不同的fabric，需要不同的`crypto-config`，注意区分。
