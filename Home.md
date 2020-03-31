
# 1 快速上手

通过[该文档](https://github.com/meshplus/bitxhub/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)的步骤快速搭建相关环境，体验2个应用链间的跨链互操作。

# 2 使用流程

如果想自己搭建相关的跨链环境，那么具体使用流程如下：

## 2.1 环境准备

### 2.1.1 部署中继链

参考[BitXHub使用文档](https://github.com/meshplus/bitxhub/wiki/BitXHub%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)进行中继链的部署。

### 2.1.2 部署跨链网关

参考[Pier使用文档](https://github.com/meshplus/pier/wiki/Pier%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)进行跨链网关的部署。
跨链网关启动前需要先进行应用链的注册、验证规则的部署和跨链管理合约的部署。

**注册应用链**

参考[应用链的注册](https://github.com/meshplus/pier/wiki/Pier%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E5%BA%94%E7%94%A8%E9%93%BE%E6%B3%A8%E5%86%8C)文档进行相应应用链的注册。

**部署验证规则**

参考[部署验证规则](https://github.com/meshplus/pier/wiki/Pier%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#%E9%83%A8%E7%BD%B2%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99)文档进行验证规则的部署，目前我们只提供了fabric验证规则的样例，如果需要接入其他的区块链，那么需要自己进行相应验证规则的编写，具体的细节可以参考[验证引擎规则编写](https://github.com/meshplus/bitxhub/wiki/%E9%AA%8C%E8%AF%81%E5%BC%95%E6%93%8E%E8%A7%84%E5%88%99%E7%BC%96%E5%86%99)文档。

**部署跨链管理合约**

目前我们提供了fabric跨链管理合约的样例，如果需要接入不同区块链，那么需要自己进行相应跨链管理合约的编写，具体的细节可以参考[跨链合约编写文档](https://github.com/meshplus/bitxhub/wiki/%E8%B7%A8%E9%93%BE%E5%90%88%E7%BA%A6%E7%BC%96%E5%86%99%E6%96%87%E6%A1%A3)。

## 2.2 跨链操作指南

成功搭建环境后即可在自己的应用链上进行跨链操作，发起跨链交易。

### 2.2.1 改造业务合约

已有的业务合约如果想跨链，那么需要参考我们的[改造业务合约文档](https://github.com/meshplus/bitxhub/wiki/%E8%B7%A8%E9%93%BE%E5%90%88%E7%BA%A6%E7%BC%96%E5%86%99%E6%96%87%E6%A1%A3#%E6%94%B9%E9%80%A0%E4%B8%9A%E5%8A%A1%E5%90%88%E7%BA%A6)进行相应的改造。

### 2.2.2 跨链调用

改造完业务合约并在应用链上进行升级后，即可通过调用相应的合约方法进行跨链调用了。
