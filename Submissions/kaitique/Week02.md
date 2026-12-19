# PKUBA 区块链共学｜第 2 周学习笔记：ERC-20 授权与链上资产流动

## 0. 基本信息与 Sepolia 合约地址

- **测试网络**：Ethereum Sepolia（Chain ID `11155111`）
- **我发行的 ERC-20 代币合约地址（`T`）**：[`0x125ce032d5Fbd9AbF590F0f8C45053eC93658A18`](https://sepolia.etherscan.io/address/0x125ce032d5Fbd9AbF590F0f8C45053eC93658A18)
  - 名称（`name`）：`kaai`
  - 简称（`symbol`）：`KAAI`
  - 小数位（`decimals`）：`2`
  - 总发行量（`totalSupply`，记作 `S`）：`100000`（即 `1,000.00 KAAI`，能被 20 整除：10% = `10000`，15% = `15000`，5% = `5000`）
- **测试账户 A**：[`0xAF6ed0CA6A63F117F3666fbAf36Ad73c54E604a9`](https://sepolia.etherscan.io/address/0xAF6ed0CA6A63F117F3666fbAf36Ad73c54E604a9)
- **指定接收地址 B**：[`0x22C20845Cc25612d6daBDDd6274627f9749006c6`](https://sepolia.etherscan.io/address/0x22C20845Cc25612d6daBDDd6274627f9749006c6)
- **PKUBA Treasury 合约（`V`）**：[`0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B`](https://sepolia.etherscan.io/address/0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B)

---

## 1. Lab 1｜发行并转移 `kaai` 代币

### 合约代码（`src/MyToken.sol`）

基于 OpenZeppelin Contracts `v5.4.0` 的 `ERC20.sol` 实现，在构造函数中一次性 `_mint` 全部代币给账户 A，之后不再增发，转账无手续费：

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    uint8 private constant TOKEN_DECIMALS = 2;
    uint256 private constant INITIAL_SUPPLY = 1_000 * (10 ** TOKEN_DECIMALS); // S = 100000

    constructor() ERC20("kaai", "KAAI") {
        _mint(msg.sender, INITIAL_SUPPLY);
    }

    function decimals() public pure override returns (uint8) {
        return TOKEN_DECIMALS;
    }
}
```

### 第 1 笔 · 部署并发行代币

- **交易哈希**：[`0x7dd1404ef098d50a3914bfcf943e91d39d5c8f54ab55a920961a5424db508562`](https://sepolia.etherscan.io/tx/0x7dd1404ef098d50a3914bfcf943e91d39d5c8f54ab55a920961a5424db508562)（区块 `12368364`，`status = 1`）
- **部署结果**：`T = 0x125ce032d5Fbd9AbF590F0f8C45053eC93658A18`，`balanceOf(A) = 100000`
- **观察与思考（为什么还没转账就有 `Transfer` 事件？）**：
  - 部署回执的 `logs` 中已经包含一条由 `T` 发出的 `Transfer` 事件：`from = 0x0000000000000000000000000000000000000000`（零地址）、`to = A`、`value = 100000`（`0x186a0`）。
  - 原因是构造函数调用了 `_mint(msg.sender, INITIAL_SUPPLY)`。ERC-20 标准规定铸造新代币必须触发一条从零地址转给接收者的 `Transfer` 事件，以便区块浏览器和链上索引器追踪代币的发行来源。

### 第 2 笔 · 向指定地址 B 转账 10%（`S / 10 = 10000`）

- **调用**：`T.transfer(B, 10000)`
- **交易哈希**：[`0xe7e4ad45082059c6608ace07c059faf21e1095b29130d85af2856f27e87c7f86`](https://sepolia.etherscan.io/tx/0xe7e4ad45082059c6608ace07c059faf21e1095b29130d85af2856f27e87c7f86)（区块 `12368407`，`status = 1`）
- **核对结果**：
  - **交易 `to` 地址**：`0x125ce032d5Fbd9AbF590F0f8C45053eC93658A18`（是**代币合约 `T`**，而不是接收人 `B`）。
  - **原因与事件核对**：ERC-20 代币的余额本质上记录在代币合约 `T` 的内部账本中。转账时虽然交易携带的原生 ETH `value = 0`，但账户 A 通过调用 `T` 的 `transfer` 方法修改账本，并在回执 `logs` 中由 `T` 发出 `Transfer(A → B, 10000)` 事件（`data = 0x2710`）。据此可以明确看出 `100.00 KAAI` 已从 A 转移到了 B（`balanceOf(A) = 90000`，`balanceOf(B) = 10000`）。

---

## 2. Lab 2｜授权、存款、提款与撤销授权

### 未授权前的 `eth_call` 模拟存款（不计入 6 笔交易）

执行 `cast call $V "deposit(address,uint256)" $T 10000 --from $A --rpc-url $RPC_URL`，返回回滚错误：

```text
execution reverted, data: "0xfb8f41b2
  00000000000000000000000089a4a2e316139b67c7c458a1ef5b924a948c6e0b
  0000000000000000000000000000000000000000000000000000000000000000
  0000000000000000000000000000000000000000000000000000000000002710"
```

- **原因分析**：错误选择器 `0xfb8f41b2` 对应 OpenZeppelin 的 `ERC20InsufficientAllowance(spender=V, allowance=0, needed=10000)`。
- 这次的调用链是 `A → V(Treasury) → T(MyToken)`。当 `V` 在 `deposit` 内部调用 `T.transferFrom(A, V, 10000)` 时，**`T` 看到的直接调用者 `msg.sender` 是 `V`** 而不是 `A`。此时 `allowance(A, V) = 0`，`A` 尚未允许 `V` 代扣代币，因此即使 `A` 还有 `90000` 余额，也会直接被 `T` 拦截回滚。

### 第 3–6 笔交易记录与全流程状态核对

| 交易 | 操作与调用 | 交易哈希（Sepolia） | `balanceOf(A)` | `balanceOf(V)` | `allowance(A, V)` | `credit(T, A)` | 关键观察 |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 模拟前基准 | 完成第 2 笔后 | — | `90000` | `0` | `0` | `0` | 尚未授权，无法 `deposit` |
| **第 3 笔 · 授权 15%** | `T.approve(V, 15000)` | [`0x94c357...745e39`](https://sepolia.etherscan.io/tx/0x94c35787791dcb61279b9fc22a5271c5d8567668afb19643dbc40a437c745e39)（区块 `12368478`） | `90000` | `0` | `15000` | `0` | **A 的余额没有变化**；只发出 `Approval(A, V, 15000)` 事件，给了 V 最多划扣 150 枚的权限 |
| **第 4 笔 · 存入 10%** | `V.deposit(T, 10000)` | [`0x21dc90...bd721d8`](https://sepolia.etherscan.io/tx/0x21dc902c2eda13ddecd4736c039f42e79f05b6d5c7f16df70163d5836bd721d8)（区块 `12368496`） | `80000` | `10000` | `5000` | `10000` | 划扣后**授权额度剩 `5000`（5%）**；回执同时产生两条事件：`T` 的 `Transfer(A→V, 10000)` 与 `V` 的 `Deposit(T, A, 10000)` |
| **第 5 笔 · 取出 5%** | `V.withdraw(T, 5000)` | [`0xe6b14c...bd0912b`](https://sepolia.etherscan.io/tx/0xe6b14c05eb9a8d201e91b2ec4d1fe9e476590d044690b7765a5653648bd0912b)（区块 `12368503`） | `85000` | `5000` | `5000` | `5000` | **变的是可提取存款 `credit(T, A)`**（`10000→5000`），**授权额度不变**（仍是 `5000`）；回执产生 `Transfer(V→A, 5000)` 与 `Withdraw(T, A, 5000)` |
| **第 6 笔 · 撤销授权** | `T.approve(V, 0)` | [`0x32b195...dd6ed2f`](https://sepolia.etherscan.io/tx/0x32b19502b6d5e888894d2609cc4aad352f1b82f490d70b9f1579b4de8dd6ed2f)（区块 `12368515`） | `85000` | `5000` | `0` | `5000` | 授权额度归零，但 `credit(T, A)` 仍为 **`5000`（5%）**，存在金库里剩余的 `50.00 KAAI` **依然可以取回** |

---

## 3. 本周收获与核心结论

1. **回到开头的问题（两笔 100 枚，哪一笔能自己取回？）**：
   - 转给 B 的 100 枚是通过 `T.transfer` 直接修改了代币归属，B 成为新持有人，没有 B 的操作无法取回；
   - 通过 `V.deposit` 存入 Treasury 的 100 枚，不仅在 `T` 里完成了 `A → V` 的代币转移，还在 `V` 的内部账本 `credit[T][A]` 里记下了可提取债权，因此可以通过 `V.withdraw` 自己取回。
   - 对比 Lab 1 第 2 笔转账回执与 Lab 2 第 4 笔存款回执：**两笔都有 `T` 发出的 `Transfer` 事件，但只有第 4 笔 `V.deposit` 额外留下了 `V` 发出的 `Deposit` 事件**。这也解释了为什么不能直接 `transfer` 把币转给协议合约——直接 `transfer` 不会触发协议的记账逻辑，代币会“无主化”而无法取回。
2. **彻底分清了「代币账本」和「业务合约账本」**：
   - `balanceOf` 和 `allowance` 存在 **代币合约 `T`** 里，管的是“谁拥有多少币”以及“谁有权从我账上代扣多少币”；
   - `credit` 存在 **金库合约 `V`** 里，管的是“协议欠我多少可提取存款”。
   - 因此 `withdraw` 减少的是 `credit` 而不是 `allowance`；最后把 `allowance` 撤销归零（`approve(V, 0)`），只是收回 V 未来从我钱包继续扣款的权限，完全不影响取回已经存进去的 `5000`（5%）存款。
3. **跨合约调用与 DeFi 基础范式**：
   - 上周的 `A → Caller → StateBox` 升级成了本周真实的 DeFi 交互模式 `A → Protocol(V) → ERC20(T)`：`approve` + `transferFrom` + 协议内部记账，后续在 DEX（Router）和借贷协议中都会反复见到这套机制。
