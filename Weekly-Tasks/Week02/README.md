# PKUBA 区块链共学｜第 2 周：ERC-20 授权与链上资产流动

假如你发行了 1,000 枚代币，给别人转了 100 枚，又往 PKUBA Treasury 存了 100 枚，钱包里就剩下 800 枚。

**这两笔各 100 枚的代币，哪一笔你能自己取回来？**

上周，我们通过 `StateBox` 观察合约里的数字怎么变。这周，我们来看看 ERC-20 和大家共用的 Treasury 分别记下了什么。

## 环境准备

这周我们用同一个测试账户 A 在 [Ethereum Sepolia](https://sepolia.etherscan.io/)（链 ID `11155111`）上发 **6 笔交易**。可以让 AI 帮忙写代码、跑测试、读回执。每次动手前先猜一猜，交易确认后再自己核对。

用 MetaMask 或 Foundry 准备一个专用测试账户，从 [Sepolia 水龙头](https://ethereum.org/developers/docs/networks/#sepolia)领少量测试 ETH 支付 gas。领不到可以联系 sage。不要使用 Anvil 的公开私钥，也不要把私钥或助记词交给 AI。

为了方便后面的说明，我们用 A、B、T 和 V 表示下面四个地址。每位同学的 A 和 T 各不相同，B 和 V 则由大家共用。

| 符号 | 含义 | 地址 |
| --- | --- | --- |
| A | 你本周使用的测试账户 | 你的测试钱包地址 |
| B | 本次共学指定的代币接收地址 | [`0x22C20845Cc25612d6daBDDd6274627f9749006c6`](https://sepolia.etherscan.io/address/0x22C20845Cc25612d6daBDDd6274627f9749006c6) |
| T | 你在 Lab 1 中部署的 ERC-20 代币合约 | 部署后从交易回执中获取的合约地址 |
| V | 大家共用的 PKUBA Treasury 合约 | [`0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B`](https://sepolia.etherscan.io/address/0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B#code) |

## Lab 1｜发行并转移你的 ERC-20 代币

### 第 1 笔 · 发行代币

你想给自己的代币取什么名字？打算发多少枚？我们先在 Foundry 项目里安装 OpenZeppelin Contracts。

```bash
forge install OpenZeppelin/openzeppelin-contracts@v5.4.0 --no-git
```

基于 [OpenZeppelin 的 ERC-20 实现](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.4.0/contracts/token/ERC20/ERC20.sol)编写 `src/MyToken.sol`。自定 `name`、`symbol`、`decimals` 和发行量。在构造函数中用 `_mint` 把全部代币一次性发给 A，之后不再增发，转账不收手续费。

合约用整数记账。比如发行 1,000 枚代币，`decimals = 2` 时，`totalSupply()` 返回 `100000`。我们把这个整数记作 **S**。后面的百分比都按 S 计算，所以选一个大于 0 且能被 20 整除的 S。

先在本地测试，再用 A 部署到 Sepolia。把新代币的合约地址记作 **T**，查一下 `balanceOf(A)`。打开部署回执，看看第一条 `Transfer` 事件。你还没给谁转过账，为什么已经有这条记录了？

### 第 2 笔 · 向指定地址 B 转账

用 A 调用 T 的 `transfer(B, S / 10)`，把总发行量的 10% 转给 B。发送前先猜一猜，区块浏览器里这笔交易的 `To` 会是 B 还是 T？

交易确认后，把交易的 `to`、`Transfer` 事件里的接收地址和 B 的余额变化放在一起看。即使交易的 `value` 是 0 ETH，你能看出代币转给了谁吗？

## Lab 2｜授权、存款与提款

这次我们也从 A 转出 10%，但希望以后能自己取回。还记得上周的 `A → Caller → StateBox` 吗？这次的调用路径是 `A → Treasury → 代币合约`。A 调用 V 的 `deposit`，V 再调用 T 的 `transferFrom`。这时 T 看到的 `msg.sender` 是谁？

**存款要调用 V 的 `deposit`。直接用 `transfer` 转到 V 的代币无法通过 Treasury 取回。**

先用 A 的身份通过 `eth_call` 模拟一次存款。下面的 `N` 和 Lab 1 的转账数量相同，都是 S 除以 10 得到的整数。在终端里设置 A、T、V、N 和 Sepolia 的 `RPC_URL` 后运行下面的命令。

```bash
cast call "$V" "deposit(address,uint256)" "$T" "$N" --from "$A" --rpc-url "$RPC_URL"
```

这次模拟不需要签名，不计入 6 笔交易。看看报错，A 明明还有足够的代币，为什么存不进去？

### 第 3–6 笔 · 授权、存入、取出和撤销授权

A 可以通过 `approve` 指定 V 最多能从自己账户转走多少代币。我们把这个额度叫作授权额度。先读一下 T 的 `allowance(A, V)` 和 V 的 `credit(T, A)`。前者是剩余授权额度，后者是 A 可以提取的存款。

每笔交易确认后，核对这两个数和 A、V 的代币余额，再做下一步。

| 交易 | 用 A 调用 | 确认后看什么 |
| --- | --- | --- |
| 3 · 授权 15% | T 的 `approve(V, 3 * S / 20)` | A 的余额变了吗？ |
| 4 · 存入 10% | V 的 `deposit(T, S / 10)` | 还剩多少授权额度？ |
| 5 · 取出 5% | V 的 `withdraw(T, S / 20)` | 变的是授权额度，还是可提取的存款？ |
| 6 · 撤销授权 | T 的 `approve(V, 0)` | 现在还能取回多少？ |

最后，把 Lab 1 的转账回执和第 4 笔的存款回执放在一起看。两笔都有 `Transfer` 事件，哪一笔还留下了 `Deposit` 事件？
之后我们学习 DEX 和借贷协议时，我们还会遇到类似的授权、资产转移和记账机制。

本周只需在 `Submissions/YourGitHubID/` 下提交一份 `Week02.md`。在学习笔记中简单写写本周的收获，并附上你在 Sepolia 上发行的 ERC-20 代币合约地址。
