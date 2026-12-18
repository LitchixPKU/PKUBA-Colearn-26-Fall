# Week 01｜智能合约调用与状态变化

王苗 · Miao0532 · 2026-12-13

实验在 Anvil 1.7.1 本地链（链 ID 31337）上完成。使用 solc 0.8.30 编译 Solidity 合约，通过脚本调用 JSON-RPC，读取状态并用 ethers 解码事件。三个实验沿用同一个 StateBox。以下费用均为本地测试 ETH。

| 角色 | 地址 |
| --- | --- |
| 账户 A | `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266` |
| StateBox | `0x5fbdb2315678afecb367f032d93f642f64180aa3` |
| Caller | `0x9fe46736679d2d9a65f0992f2272de9f3c7fa6e0` |

StateBox 的 write(next) 在 next 等于 13 时回滚。其余情况下，合约保存新值和直接调用者 msg.sender，并发出 ValueChanged(调用者, 旧值, 新值)。Caller 的 forward(next) 只负责转调 write(next)。

## 实验记录

下表的 value 和 lastCaller 都是每一步执行完后重新查询的结果。区块 1 和 3 分别部署了 StateBox 和 Caller。

| 操作 | value | lastCaller | 回执与事件 |
| --- | ---: | --- | --- |
| 部署 StateBox | 0 | 零地址 | 初始状态 |
| A 模拟 write(7) | 0 | 零地址 | 无链上交易回执 |
| A 发送 write(7) | 7 | A | 区块 2，status = 1，1 条 ValueChanged(A, 0, 7) |
| A 发送 forward(9) | 9 | Caller | 区块 4，status = 1，1 条 ValueChanged(Caller, 7, 9) |
| A 发送 forward(13) | 9 | Caller | 区块 5，status = 0，0 条日志 |

## 作业问答

### 1. 同样写入 7，为什么只有交易改变了 value？

预期模拟后仍为 0，发送成功后才变为 7。实测与预期一致。eth_call 在临时状态上执行代码，结束后丢弃修改。它返回的 0x 表示 write 没有返回数据，不能用来判断存储值。重新读取时，value 仍是 0，lastCaller 仍是零地址。实际交易成功后，两个字段才变成 7 和 A，StateBox 发出的事件也记录了从 0 到 7 的变化。

### 2. 谁发起交易，谁调用了 StateBox？

调用路径为 A → Caller.forward(9) → StateBox.write(9)。回执中 from 是 A，to 是 Caller。进入 Caller 时，msg.sender 是 A。进入 StateBox 时，直接调用者变成 Caller，所以 lastCaller 保存的是 Caller 的地址。

日志里也有两个不同角色。日志的 address 是执行 emit 的 StateBox，而事件参数 caller 是调用它的 Caller。两者可以从同一条日志中核对。

### 3. 写入 13 后发生了什么？失败为什么仍要付费？

这笔交易设置了 200,000 gas 上限，实际进入区块 5。StateBox 拒绝 13，Caller 没有捕获错误，回滚传到最外层。回执 status = 0，日志为空，状态仍为 (9, Caller)。仅看 lastCaller 无法判断成败，因为前后都是 Caller，还要结合 value 和回执。

回执给出 gasUsed = 25,283，effectiveGasPrice = 1,589,182,845 wei/gas。按实际用量计费：

25,283 × 1,589,182,845 = **40,179,309,870,135 wei**，即 **0.000040179309870135 ETH**。

账户 A 在这笔交易前后的余额差与计算结果一致。回滚能撤销合约写入和日志，但节点已经执行了调用和条件检查，这部分计算消耗的 gas 仍需支付。

## 本地交易哈希

- write(7) — `0xc8de64bac0b92bed66f13c432d9f2668b717230ff73f1c2265bbd5c759fcf064`
- forward(9) — `0x691ee197fd17eb4c49e41c6b3b8ed273ffd0e1bcbc3d2ec591157d73fb4d3fe5`
- forward(13) — `0x81d55e5a2920cc8f310297670c162af772d2404962ecc088a81eb3ce4636eee5`
