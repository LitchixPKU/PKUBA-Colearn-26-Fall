# Week 01 实验记录与作业

## 0. 环境与部署信息

- 本地链：Anvil（`http://127.0.0.1:8545`，Chain ID `31337`）
- 账户 A：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`
- `StateBox` 地址：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（初始 `value = 0`，`lastCaller = 0x0000000000000000000000000000000000000000`）
- `Caller` 地址：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`
- `Caller`（选做重部署）地址：`0x5FC8d32690cc91D4c39d9d3abcBD16989F875707`

---

## 1. 实验观察记录

### 实验一：`eth_call` 模拟 vs 真实交易（写入 7）

1. **`eth_call` 模拟 `StateBox.write(7)`**：返回 `0x`（未报错）。再次查询状态：`value = 0`，`lastCaller = 0x0000000000000000000000000000000000000000`，链上状态未变。
2. **发送真实交易 `StateBox.write(7)`**：
   - `txHash`：`0xf7b973440b9743a73c973f9b20bbd3081dd0a1662e689d5e325e5f7dcabd43fe`（Block `#2`）
   - `status`：`1 (success)`，`gasUsed = 67846`，`effectiveGasPrice = 876992935` wei
   - `logs`：产生 1 条 `ValueChanged` 事件（发出者 `StateBox`，`caller = 账户 A`，`oldValue = 0`，`newValue = 7`）
   - 交易后查询状态：`value = 7`，`lastCaller = 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）

### 实验二：跨合约调用 `Caller.forward(9)`

- `txHash`：`0xe5c1693b916715237dfb6c07856488c6db872528fac22a1a2cbf7ca2cb149cee`（Block `#4`）
- `status`：`1 (success)`，`gasUsed = 39148`，`effectiveGasPrice = 673258580` wei
- 地址核对：
  - 交易 `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
  - 交易 `to`：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller`）
  - 事件发出者 `logs[0].address`：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（`StateBox`，事件中 `caller = Caller`，`oldValue = 7`，`newValue = 9`）
  - 交易后 `StateBox` 状态：`value = 9`，`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller`）

### 实验三：触发回滚 `Caller.forward(13)`

- 通过 `--gas-limit 200000` 强制发送交易：
  - `txHash`：`0x5669e17fec7fd5dd0a8cf99796889961eb0e7beac4ebac806d43ac5380e1afc0`（Block `#5`）
  - `status`：`0 (failed)`，`revertReason = "13 is not allowed"`
  - `logs`：`[]`（无事件）
  - 交易后 `StateBox` 状态：`value = 9`，`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（均未变化）
  - 实际费用：`gasUsed = 27417`，`effectiveGasPrice = 589320898` wei，合计 `16,157,411,060,466 wei`（`0.000016157411060466 ETH`）

### 选做实验：`Caller.forwardTwice(11, 13)` 原子性验证

- 仅重新部署 `Caller`（`0x5FC8d32690cc91D4c39d9d3abcBD16989F875707`），指向原 `StateBox`，以 `--gas-limit 200000` 发送 `forwardTwice(11, 13)`：
  - `txHash`：`0xca343b1ba1c9150fd556cb58de9947340156b693c12eb03d5d9fac4e03693e62`（Block `#7`）
  - `status`：`0 (failed)`，`revertReason = "13 is not allowed"`，`logs = []`
  - `gasUsed = 40803`，`effectiveGasPrice = 452588159` wei，合计 `18,466,954,651,677 wei`（`0.000018466954651677 ETH`）
  - 交易后 `StateBox` 状态仍为 `value = 9`、`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（旧 `Caller`）。虽然第一次 `write(11)` 实际执行并消耗了更多 Gas，但第二次 `write(13)` 回滚导致整笔交易的状态修改和事件全部撤销，体现了交易的原子性。

---

## 2. 作业问答

### 1. 模拟执行和实际发交易时，`value` 的变化有什么不同？为什么？
- **不同**：`eth_call` 模拟执行 `write(7)` 后，链上 `value` 仍为 `0`；发送真实交易后，`value` 变为 `7`。
- **原因**：`eth_call` 只是节点在本地临时状态副本上试跑代码并返回结果，不签名、不上链、不写入区块；只有真实交易被打包进区块并执行成功后，状态变更才会持久化到链上。

### 2. 实验二里，交易 `from`、`to` 和 `StateBox` 记录的 `lastCaller` 分别是什么？为什么？
- **`from`**：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
- **`to`**：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller` 合约）
- **`lastCaller`**：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller` 合约）
- **原因**：`from` 和 `to` 描述的是**整笔外部交易**的发起者（账户 A）和直接接收目标（`Caller`）；而 `lastCaller` 记录的是 `StateBox.write` 执行时的 `msg.sender`，即**当前这一层调用的直接调用者**——由 `Caller` 发起跨合约调用，因此是 `Caller` 合约地址而非账户 A。

### 3. 实验三里，合约状态变了吗？交易成功了吗？实际付了多少？为什么交易失败了还要付费？
- **合约状态**：没有变化（`value` 仍为 `9`，`lastCaller` 仍为 `Caller` 地址，且回执中 `logs` 为空）。
- **是否成功**：失败（回执 `status = 0 (failed)`，回滚原因 `13 is not allowed`）。
- **实际费用**：`27417 × 589320898 = 16,157,411,060,466 wei`（约 `0.000016157411060466 ETH`）。
- **失败仍需付费的原因**：只要交易被区块收录，节点就已经消耗了真实的计算与验证资源去执行代码（直到触发 `revert`）；Gas 费补偿的是执行开销，同时也防止攻击者零成本发送大量必败交易堵塞网络（防 DoS）。
