# Week 02 学习笔记：ERC-20 授权与链上资产流动

## 1. 合约与地址信息（Ethereum Sepolia）

- **代币合约地址 T**：`0xaaBf29c8C0b71c13E8d765931c1E34029d36a6df`
  - Sepolia Etherscan：https://sepolia.etherscan.io/address/0xaaBf29c8C0b71c13E8d765931c1E34029d36a6df
  - 代币参数：`name = "KoalaToken"`，`symbol = "KOALA"`，`decimals = 2`，总供应量 `S = 100000`（`1,000.00 KOALA`，可被 20 整除）
- **测试账户 A**：`0xE1B403B5474e011df2b6D722B24899fFDd20BF17`
- **指定接收地址 B**：`0x22C20845Cc25612d6daBDDd6274627f9749006c6`
- **PKUBA Treasury 合约 V**：`0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B`

---

## 2. 六笔交易记录与状态变化

| 序号 | 操作 | 交易哈希（Sepolia） | `balanceOf(A)` | `balanceOf(B)` | `balanceOf(V)` | `allowance(A, V)` | `credit(T, A)` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 部署 `MyToken` 并 `_mint` 给 A | `0x38f3668cb95bb87c13148363a71428aae6f0fa37909638ad4dafcea3c462adcf` | `100000` | `0` | `0` | `0` | `0` |
| 2 | `T.transfer(B, 10000)`（10%） | `0x3da2ae14077b921298f9064ce26e7a00d5569d699d0a704ffa8f97a37598071d` | `90000` | `10000` | `0` | `0` | `0` |
| 模拟 | `eth_call V.deposit(T, 10000)` | 未上链（回滚：`ERC20InsufficientAllowance`） | `90000` | `10000` | `0` | `0` | `0` |
| 3 | `T.approve(V, 15000)`（15%） | `0x9776f6099f9d34c17af22d2a487f9969eac35d00e5939cb4916b16e1c1bf8a61` | `90000` | `10000` | `0` | `15000` | `0` |
| 4 | `V.deposit(T, 10000)`（10%） | `0xbed40500d897a240351529b12ca10a26f2f147256da04cb45915bf53cfb83b16` | `80000` | `10000` | `10000` | `5000` | `10000` |
| 5 | `V.withdraw(T, 5000)`（5%） | `0x54dc41b5a535da8c898ef57729b1291827d20fac0bc3ad2c3ae5766cbd0979f7` | `85000` | `10000` | `5000` | `5000` | `5000` |
| 6 | `T.approve(V, 0)`（撤销授权） | `0xc0883b479b87c5845e951266054d9e0027ea88909eb8356556753ea3292b5eed` | `85000` | `10000` | `5000` | `0` | `5000` |

---

## 3. 本周收获与关键观察

1. **铸造（Mint）也会产生 `Transfer` 事件**：第 1 笔部署交易里虽然没给任何人转过账，但回执已经有一条 `Transfer(0x000...000 -> A, 100000)` 日志，表示 OpenZeppelin 的 `_mint` 通过从零地址转出记录新发行代币。
2. **ERC-20 转账的 `to` 是代币合约 T，而非接收人 B**：第 2 笔 `transfer(B, 10000)` 的交易 `to` 为 `T` 且 `value = 0 ETH`；真正的接收地址 `B` 和数额 `10000` 记录在 `T` 发出的 `Transfer` 事件以及 `T` 内部余额账本中。
3. **跨合约调用与授权机制（`approve` + `transferFrom`）**：调用 `V.deposit(T, 10000)` 时，调用链为 `A -> V -> T`，`T` 看到的 `msg.sender` 是 `V`。未授权前 `allowance(A, V) = 0`，因此模拟执行直接以 `ERC20InsufficientAllowance` 回滚。
4. **`allowance`（代扣授权）与 `credit`（金库存款）是两套独立账本**：
   - `approve(V, 15000)` 只写授权额度，不改变 A 的余额。
   - `deposit(T, 10000)` 扣减 10000 授权额度（剩 `5000`），同时在 `V` 中记账 `credit(T, A) = 10000`。
   - `withdraw(T, 5000)` 扣减的是可提取存款 `credit`（剩 `5000`），不影响授权额度 `allowance`。
   - `approve(V, 0)` 撤销授权后 `allowance` 归零，但已存入的 `credit(T, A) = 5000` 仍可随时取回。
5. **为什么只有存入 Treasury 的 10% 能取回**：对比第 2 笔和第 4 笔回执，两笔都有 `T` 发出的 `Transfer` 事件，但第 4 笔还多了一条由 `V` 发出的 `Deposit` 事件并在 `V` 内部登记了 `credit(T, A)`；直接 `transfer` 给 B（或直接 `transfer` 给 V）不会触发金库记账，因此无法取回。
