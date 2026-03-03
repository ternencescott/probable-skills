# 0xProbable Markets CLOB Skills

基于 bun 运行时的 0xProbable CLOB 交易工具集，使用 `@prob/clob` SDK 在 BSC 主网交易。

## 项目结构

- `scripts/config.ts` — 共享配置（SDK 初始化、钱包、常量）
- `scripts/` — 所有 CLI 脚本（详见 SKILL.md）
- 根目录旧脚本 (`buy.ts`, `check.ts`, `withdraw.ts`, `transfer_before_order.ts`) — 早期独立脚本，已被 scripts/ 替代

## 运行方式

```bash
bun run scripts/<脚本名>.ts [参数]
```

详细用法见 `SKILL.md`。

## 关键配置

- 链: BSC 主网 (chainId: 56)
- SDK: `@prob/clob@0.5.0`
- 运行时: bun + TypeScript
- Proxy Wallet: `0xE1e2380cDe7d1822ACbD097E85f72040AB106f42`
- EOA: `0xDDDddDcF23631d075C48e4669a5c0C227d5DdddD`
- USDT (BSC, 18 decimals): `0x55d398326f99059ff775485246999027b3197955`
- API baseUrl 由 SDK 在 chainId=56 时自动设置

## 注意事项

- 使用 `bsc`（主网）而非 `bscTestnet`，否则 proxy wallet 地址不匹配
- BSC 上 USDT 使用 18 decimals（formatEther），非 6 decimals
- `feeRateBps` 设为 175n（最低手续费）
- Proxy wallet 是 Gnosis Safe (threshold=1)，提款通过 `execTransaction` 签名执行
- 公共 API 脚本无需 PRIVATE_KEY，交易类脚本需要
