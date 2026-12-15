# Week 01 · 智能合约调用与状态变化

## 0. 环境与账户

- 工具版本：Foundry v1.10.1（`forge` / `anvil` / `cast`）
- 本地链：`anvil --host 127.0.0.1 --port 8545`，chainId `31337`
- 账户 A（Anvil 默认测试账户 #0）：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`
- `StateBox` 合约地址：`0x5FbDB2315678afecb367f032d93F642f64180aa3`
- `Caller` 合约地址：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`

## 1. 合约代码与初始状态

### StateBox.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract StateBox {
    uint256 public value;
    address public lastCaller;

    event ValueChanged(address indexed caller, uint256 oldValue, uint256 newValue);

    function write(uint256 next) external {
        require(next != 13, "StateBox: 13 is not allowed");

        uint256 oldValue = value;
        value = next;
        lastCaller = msg.sender;

        emit ValueChanged(msg.sender, oldValue, next);
    }
}
```

### Caller.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

interface IStateBox {
    function write(uint256 next) external;
}

contract Caller {
    IStateBox public immutable stateBox;

    constructor(address _stateBox) {
        stateBox = IStateBox(_stateBox);
    }

    function forward(uint256 next) external {
        stateBox.write(next);
    }

    function forwardTwice(uint256 a, uint256 b) external {
        stateBox.write(a);
        stateBox.write(b);
    }
}
```

部署后读取初始状态：

```bash
cast call $SB "value()(uint256)" --rpc-url http://127.0.0.1:8545       # 0
cast call $SB "lastCaller()(address)" --rpc-url http://127.0.0.1:8545  # 0x0000000000000000000000000000000000000000
```

`public` 状态变量会自动生成同名 getter；未显式赋初值时，`uint256` 默认为 `0`，`address` 默认为零地址。

## 2. 实验一：`eth_call` 模拟 vs 实际交易写入 7

### 第一步：`eth_call` 模拟 `write(7)`

```bash
cast call $SB "write(uint256)" 7 --from $A --rpc-url http://127.0.0.1:8545
```

- **动手前猜想**：模拟能跑通（返回 `0x`，因为 `write` 没有返回值），但链上的 `value` 和 `lastCaller` 不会变。
- **实际读取结果**：`value = 0`，`lastCaller = 0x0000...0000`，账户 A 的 nonce 仍为 `1`。与猜想一致。

### 第二步：发送真实交易 `write(7)`

```bash
cast send $SB "write(uint256)" 7 --from $A --private-key $PK --rpc-url http://127.0.0.1:8545
```

- **交易哈希**：`0xa719cfc6ebb7e6c96af419babd46fdb6b3dc8daabbfe736353d5d37aaa48313a`
- **链上状态**：`value = 7`，`lastCaller = 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A），nonce 变为 `2`。
- **交易回执关键字段**：
  - `status`: `1 (success)`
  - `from` / `to`：账户 A → `StateBox`
  - `gasUsed`: `67846`
  - `logs`（1 条 `ValueChanged` 事件）：
    - `address`（事件发出者）：`0x5fbdb2315678afecb367f032d93f642f64180aa3`（`StateBox`）
    - `topics[0]`：`0xe435f0fbe584e62b62f48f4016a57ef6c95e4c79f5babbe6ad3bb64f3281d261`，即 `keccak256("ValueChanged(address,uint256,uint256)")`
    - `topics[1]`：`0x000000000000000000000000f39fd6e51aad88f6f4ce6ab8827279cfffb92266`（`indexed caller` = 账户 A）
    - `data`：解码后为 `oldValue = 0`，`newValue = 7`

## 3. 实验二：通过 `Caller` 跨合约写入 9

账户 A 发送交易调用 `Caller.forward(9)`：

```bash
cast send $CALLER "forward(uint256)" 9 --from $A --private-key $PK --rpc-url http://127.0.0.1:8545
```

- **交易哈希**：`0x0d61f7601de46eec6179b7b3dccf0b036a8ef408ef56e6c04a25a5425336c787`
- **`StateBox` 状态**：
  - `value = 9`
  - `lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（**Caller 合约地址**，不再是账户 A）
- **交易字段**：
  - `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
  - `to`：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller`）
  - `input`：`0x4fa679d8...0009`（`forward(uint256)` 选择器 + 参数 `9`）
- **交易回执与事件**：
  - `status`: `1 (success)`，`gasUsed`: `37014`
  - `logs[0].address`（事件发出者）：`0x5fbdb2315678afecb367f032d93f642f64180aa3`（**StateBox**，因为 `emit` 是在 `StateBox` 里执行的）
  - `topics[1]`（事件里的 `caller`）：`0x...9fe46736679d2d9a65f0992f2272de9f3c7fa6e0`（**Caller**）
  - `data`：`oldValue = 7`，`newValue = 9`
- **Call trace（`cast run`）**：

```text
Caller::forward(9)
  └─ StateBox::write(9)
       └─ emit ValueChanged(caller: 0x9fE4...fa6e0, oldValue: 7, newValue: 9)
```

## 4. 实验三：通过 `Caller` 写入被禁止的 13

账户 A 发送交易调用 `Caller.forward(13)`，显式指定 gas 上限以让交易真正上链：

```bash
cast send $CALLER "forward(uint256)" 13 --gas-limit 200000 --from $A --private-key $PK --rpc-url http://127.0.0.1:8545
```

- **交易哈希**：`0x96049eebda269c23a1d46608bc9dbb3ef75a8668e830634589a43fee3a9af4cf`
- **执行后的 `StateBox` 状态**：`value = 9`，`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`，**均未改变**。
- **交易回执**：
  - `status`: `0 (failed)`
  - `revertReason`: `StateBox: 13 is not allowed`
  - `logs`: `[]`（**没有任何事件**，连日志也一起回滚了）
  - `gasUsed`: `25283`
  - `effectiveGasPrice`: `8 wei`（Anvil 本地链一直出空块，EIP-1559 base fee 持续衰减到接近 0，所以单价很低）
  - **实际交易费用**：`25283 × 8 = 202264 wei`（约 `0.000000000000202264 ETH`）
- **Call trace**：

```text
Caller::forward(13)
  └─ StateBox::write(13)
       └─ ← [Revert] StateBox: 13 is not allowed
  ← [Revert] StateBox: 13 is not allowed
```

## 5. 选做：原子性实验 `forwardTwice(11, 13)`

账户 A 调用 `Caller.forwardTwice(11, 13)`：第一次 `write(11)` 本可成功，第二次 `write(13)` 触发回滚。

- **交易哈希**：`0x3bd13eb713195de233845947603a933faae4626871d5456bd20ee1274553b3cd`
- **回执**：`status = 0 (failed)`，`logs = []`，`gasUsed = 35757`（比实验三多，因为第一次写入实际执行了存储修改，之后才回滚，计算和存储操作消耗的 gas 仍照付），费用 `35757 × 8 = 286056 wei`。
- **最终状态**：`value` 仍为 `9`，`lastCaller` 仍为 `Caller`，第一次写入 `11` 的状态和事件**都没有留下**。
- **理解**：一笔交易是原子的（atomicity）——要么全部生效，要么全部撤销。链上套利正是利用这一点，把多步兑换/借还放在同一笔交易里，最后检查利润是否达标；不达标就 revert，只损失 gas 费，不会暴露在半途的价格风险中。

## 6. 作业题

### 1. 模拟执行和实际发交易时，`value` 的变化有什么不同？为什么？

- **现象**：用 `eth_call` 模拟 `write(7)` 后，`value` 仍是 `0`；用 `cast send` 发真实交易后，`value` 变成了 `7`。
- **原因**：`eth_call` 只是节点在本地临时起一份状态快照来执行一遍代码、返回执行结果，执行完就把快照丢弃，不签名、不广播、不进区块，也不消耗链上 gas。而真实交易经过账户签名、广播、被打包进区块并由全网节点执行达成共识后，状态变更才会真正写入链上存储。

### 2. 实验二里，交易 `from`、`to` 和 `StateBox` 记录的 `lastCaller` 分别是什么？为什么？

- `from` 是**账户 A**（`0xf39F...2266`）：账户 A 是这笔交易的发起者（也是 `tx.origin`）。
- `to` 是 **`Caller` 合约**（`0x9fE4...fa6e0`）：账户 A 直接调用的是 `Caller.forward(9)`。
- `lastCaller` 也是 **`Caller` 合约**（`0x9fE4...fa6e0`）：`StateBox` 里记录的是 `msg.sender`，它代表**当前这一层调用的直接调用者**。账户 A 先调用 `Caller`，再由 `Caller` 去调用 `StateBox.write(9)`，所以对 `StateBox` 来说，直接调用它的是 `Caller` 合约，而不是账户 A。

### 3. 实验三里，合约状态变了吗？交易成功了吗？实际付了多少？为什么交易失败了还要付费？

- **合约状态没变**：`value` 还是 `9`，`lastCaller` 还是 `Caller`，事件日志 `logs` 为空，`StateBox` 里的所有修改都被回滚了。
- **交易执行失败，但已上链**：交易被收录进了区块（区块高度 191），但回执里的 `status = 0 (failed)`，表示执行过程中触发了 `revert`（`next == 13` 不满足 `require`）。
- **实际付费**：`gasUsed × effectiveGasPrice = 25283 × 8 wei = 202264 wei`。
- **为什么失败还要付费**：交易从被节点接收、验签、打包进区块，到 EVM 逐条执行指令（直到触发 `require` 回滚为止），都真实消耗了验证者和全节点的计算、存储与带宽资源。如果失败交易不收费，任何人都可以零成本构造大量必然失败的复杂交易来白白占用网络算力（DoS 攻击）。因此，EVM 的设计是：**回滚业务状态和事件日志，但保留 nonce 递增和 gas 扣费**。
