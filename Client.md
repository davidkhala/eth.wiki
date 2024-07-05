https://blog.web3labs.com/a-comparison-of-ethereum-clients

客户端可以运行三种类型的节点：轻节点、全节点和归档节点

# [节点运维](https://ethereum.org/zh/developers/docs/nodes-and-clients/run-a-node/#operating-the-node)
[Vendors: node as a service](https://ethereum.org/zh/developers/docs/nodes-and-clients/nodes-as-a-service/#popular-node-services)

在[合并](https://ethereum.org/zh/roadmap/merge/)之后，运行以太坊节点需要两种客户端，

# [execution clients (EL)](https://ethereum.org/zh/developers/docs/nodes-and-clients/#execution-clients)
- Responsible for executing smart contracts and transactions on the network
- aka “以太坊 1”客户端，执行引擎


## [Geth](https://geth.ethereum.org/)
aka. go-ethereum
## [Hyperledger Besu](https://besu.hyperledger.org/en/stable/)
- Support privacy and permissioning through its integration with the Tessera
  - Tessera can be used to create private transactions.

# [consensus clients (CL)](https://ethereum.org/zh/developers/docs/nodes-and-clients/#consensus-clients)
- responsible for providing consensus or agreement between nodes
- “以太坊 2”客户端，信标节点
- 名为“验证者”的第三种软件，它们可被添加到共识客户端中，使节点能参与保护网络安全。

## [Teku](https://docs.teku.consensys.net/en/latest/)
## [Lighthouse](https://lighthouse-book.sigmaprime.io/)
## [Lodestar](https://lodestar.chainsafe.io/)

