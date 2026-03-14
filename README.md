// SPDX-License-Identifier: CC-BY-4.0

# Hyperledger Fabric 示例

您可以使用 Fabric 示例来开始学习 Hyperledger Fabric，探索重要的 Fabric 功能，并学习如何使用 Fabric SDK 构建与区块链网络交互的应用程序。如需了解更多关于 Hyperledger Fabric 的信息，请访问 [Fabric 文档](https://hyperledger-fabric.readthedocs.io/zh_CN/latest)。

注意：此分支包含最新 Fabric 版本的示例。对于旧版本，请参考对应的分支：

- [release-2.2](https://github.com/hyperledger/fabric-samples/tree/release-2.2)
- [release-1.4](https://github.com/hyperledger/fabric-samples/tree/release-1.4)

## 开始使用 Fabric 示例

要使用 Fabric 示例，您需要下载 Fabric Docker 镜像和 Fabric CLI 工具。首先，请确保已安装所有 [Fabric 前置要求](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/prereqs.html)。然后按照文档中的说明 [安装 Fabric 示例、二进制文件和 Docker 镜像](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/install.html) 进行操作。

## 测试网络

示例仓库中的 [Fabric 测试网络](test-network) 提供了一个基于 Docker Compose 的测试网络，包含两个组织节点和一个排序服务节点。您可以在本地机器上运行以下示例，也可以使用它来部署和测试您自己的 Fabric 链码和应用程序。详见 [测试网络教程](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/test_network.html)。

[Kubernetes 测试网络](test-network-k8s) 示例基于 Compose 网络构建，在 Kubernetes 上运行 peer、orderer 和 CA 基础架构节点。除了提供示例 Kubernetes 指南外，Kube 测试网络还可作为在开发或 CI 工作站上编写和调试云端就绪 Fabric 客户端应用程序的平台。

## 资产转移示例和教程

资产转移系列提供了一系列示例智能合约和应用程序，演示如何使用 Hyperledger Fabric 存储和转移资产。
每个示例及其对应的教程都展示了 Hyperledger Fabric 的不同核心功能。**基础**示例介绍了如何编写智能合约以及如何使用 Fabric SDK 与 Fabric 网络交互。**账本查询**、**私有数据**和**基于状态的背书**示例展示了这些附加功能。最后，**安全转移**示例演示了如何将所有功能结合在一起，在更现实的转移场景中安全地转移资产。

| **智能合约** | **描述** | **教程** | **智能合约语言** | **应用程序语言** |
|------------|----------|---------|----------------|----------------|
| [基础](asset-transfer-basic) | 基础示例智能合约，允许您通过将数据放入账本并检索来创建和转移资产。建议 Fabric 新用户使用。 | [编写您的第一个应用程序](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/write_first_app.html) | Go, JavaScript, TypeScript, Java | Go, TypeScript, Java |
| [账本查询](asset-transfer-ledger-queries) | 账本查询示例演示了范围查询和使用范围查询的事务更新（适用于 LevelDB 和 CouchDB 状态数据库），以及如何部署索引以支持 JSON 查询（仅适用于 CouchDB 状态数据库）。 | [使用 CouchDB](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/couchdb_tutorial.html) | Go, JavaScript | Java, JavaScript |
| [私有数据](asset-transfer-private-data) | 本示例演示了私有数据集合的使用，如何通过链码生命周期管理私有数据集合，以及如何使用私有数据哈希来验证账本上的私有数据。还演示了如何使用基于客户端的所有权和访问控制来控制资产更新和转移。 | [使用私有数据](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/private_data_tutorial.html) | Go, TypeScript, Java | TypeScript |
| [基于状态的背书](asset-transfer-sbe) | 本示例演示了如何覆盖链码级背书策略以在键级（数据/资产级）设置背书策略。 | [使用基于状态的背书](https://github.com/hyperledger/fabric-samples/tree/main/asset-transfer-sbe) | Java, TypeScript | JavaScript |
| [安全转移](asset-transfer-secured-agreement) | 智能合约使用隐式私有数据集合、基于状态的背书和基于组织的所有权和访问控制来保持数据私有，并在当前所有者和买方同意的情况下安全地转移资产。 | [安全资产转移](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/secured_asset_transfer/secured_private_asset_transfer_tutorial.html) | Go | TypeScript |
| [事件](asset-transfer-events) | 事件示例演示了智能合约如何发出被与网络交互的应用程序读取的事件。 | [README](asset-transfer-events/README.md) | Go, JavaScript, Java | Go, TypeScript, Java |
| [基于属性的访问控制](asset-transfer-abac) | 使用简单的资产转移场景演示基于属性和身份的访问控制 | [README](asset-transfer-abac/README.md) | Go | 无 |

## 全栈资产转移指南

[全栈资产转移指南](full-stack-asset-transfer-guide#readme) 研讨会演示了如何开发和部署通用的 Hyperledger Fabric 资产转移解决方案。这包括链码开发、客户端应用程序开发和到生产类似环境的部署。

## 其他示例

其他示例展示了各种 Fabric 用例和应用程序模式。

| **示例** | **描述** | **文档** |
|---------|----------|---------|
| [链下数据](off_chain_data) | 学习如何使用区块事件构建用于报告和分析的链下数据库。 | [基于 Peer 通道的事件服务](https://hyperledger-fabric.readthedocs.io/zh_CN/latest/peer_event_services.html) |
| [Token SDK](token-sdk) | 围绕 Hyperledger Labs [Token SDK](https://github.com/hyperledger-labs/fabric-token-sdk) 的示例 REST API，支持隐私友好的（零知识证明）UTXO 交易。 | [README](token-sdk/README.md) |
| [Token ERC-20](token-erc-20) | 智能合约演示如何使用账户模型创建和转移同质化代币。 | [README](token-erc-20/README.md) |
| [Token UTXO](token-utxo) | 智能合约演示如何使用 UTXO（未花费交易输出）模型创建和转移同质化代币。 | [README](token-utxo/README.md) |
| [Token ERC-1155](token-erc-1155) | 智能合约演示如何使用账户模型创建和转移多种代币（同质化和非同质化）。 | [README](token-erc-1155/README.md) |
| [Token ERC-721](token-erc-721) | 智能合约演示如何使用账户模型创建和转移非同质化代币。 | [README](token-erc-721/README.md) |
| [高吞吐](high-throughput) | 学习如何设计智能合约以避免高容量环境中的交易冲突。 | [README](high-throughput/README.md) |
| [简单拍卖](auction-simple) | 运行拍卖，竞标在拍卖结束前保持私密，之后用户可以公开竞标。 | [README](auction-simple/README.md) |
| [荷兰拍](auction-dutch) | 运行拍卖，同类型商品可出售给多个买家。此示例还包括添加审计组织的能力。 | [README](auction-dutch/README.md) |

## 许可证

Hyperledger Project 源代码文件根据 Apache License, Version 2.0 (Apache-2.0) 提供，详见 [LICENSE](LICENSE) 文件。
Hyperledger Project 文档文件根据 Creative Commons Attribution 4.0 International License (CC-BY-4.0) 提供，详见 http://creativecommons.org/licenses/by/4.0/。
