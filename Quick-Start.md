We provide scripts for quick starting Fabric, Piers, and relay-chain.

Before starting, At least two machines are required for deploying app-chains.

## Deploying Fabric Network

Before running the interchain network, the necessary software like Golang and Docker should be installed. Make sure that the environment variables such as $GOPATH, $GOBIN are set correctly.

After the above software is installed, we provide scripts to install and start a simple Fabric network.

Download and start Fabric network script(ffn.sh).

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/ffn.sh
```

Start Fabric network:

**Noting:** Follow the instruction and confirm the config during script running.

```shell
bash ffn.sh down // If a local Fabric network is already running, you need to shut it down first. Otherwise, Ignore the command 
bash ffn.sh up
```

**Noting:** After the script running, there will be a `crypto-config` created in the present directory. The `chaincode.sh` and `fabric_pier.sh` showed below require the `crypto-config` folder placed in the executing directory.


## Deploy Interchain Contract

Download `chaincode` script(chaincode.sh):

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/chaincode.sh
```

Copy `crypto-config` folder into the present directory, and run the following commands:

```shell
// <fabric_ip>: Set the ip where Fabirc locates, the default is localhost
bash chaincode.sh install <fabric_ip>
```

This command will deploy three `chaincode`(`broker`, `transfer`, and`data_swapper`) on the Fabric network.

After deploying, you can use the following command to check whether the deploying is success. 

```shell
// The previous step init an account called Alice which has 1000 balance.
// <fabric_ip>: Set the ip where Fabirc locates, the default is localhost
bash chaincode.sh get_balance <fabric_ip>
```

# Start BitXhub

BitXHub relies on [golang](https://golang.org/) 和[tmux](https://github.com/tmux/tmux/wiki). Please install the software before start.

Use commands below to clone the project:

```shell
git clone git@github.com:meshplus/bitxhub.git
```

BitXHub also relies on some small tools, use commands below to install:

```shell
cd bitxhub
bash scripts/prepare.sh 
```

Finally, run the following commands to start a four nodes relay-chain.

```shell
make cluster
```

**Noting:** `make cluster` will use `tmux` to split the screen. Thus, during commands processing, better not switch the terminal.

## Start Pier

Download the related script(fabric_pier.sh):

```shell
wget https://github.com/meshplus/bitxhub/raw/master/scripts/quick_start/fabric_pir.sh
```

Copy `crypto-config` into the present directory, run the following commands to start the pier:

```shell
// <bitxhub_addr>: The GRPC address of relay-chain, the default is localhost:60011
// <fabirc_ip>: The ip address of Fabric, the default is localhost
// <pprof_port>: The port of pprof, the default is 44555
bash fabric_pier.sh start <bitxhub_addr> <fabric_ip> <pprof_port>
```

Using the following commands to get the corresponding ID of the appchain which connected to the pier.

```shell
bash fabric_pier.sh id
```

**Noting:** The interchain commands require the ID.

## Interchain Balance Transfer

Using the `chaincode.sh` which downloaded in **Deploy Interchain Contract** section to invoke relative `chaincode`.

1. Query the balance of Alice

```shell
// <fabric_ip>: Set the ip where Fabirc locates, the default is localhost
bash chaincode.sh get_balance <fabric_ip>
```

2. Send an interchain balance transaction

The following commands will transfer one Alice's token from one chain to another. 

```shell
// <fabric_ip>: Set the ip where Fabirc locates, the default is localhost
// <target_appchain_id> the ID of receiving chain (we got this variable in previous section)
bash chaincode.sh interchain_transfer <fabric_ip> <target_appchain_id>
```

3. Query Balance

We query the balance of Alice on both app-chains:

```shell
bash chaincode.sh get_balance <fabric_ip>
```

**注意：** `chaincode.sh`调用不同的fabric，需要不同的`crypto-config`，注意区分。`
**Noting:** `chaincode.sh` calls the different Fabric networks, which means the different `crypto-config` folders are required. Attention the differentiation