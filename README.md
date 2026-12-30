# OKX Wallet 安全审计笔记（2026-12-30）

> **状态：未向厂商提交；2026-12-30 按仓库所有者决定公开。**
> SDK 候选（01）已于 2026-12-30 实跑 PoC 确认，见
> [poc/RESULTS.md](poc/RESULTS.md)；Android 候选（02）仍为静态审计
> 结论，未做真机验证。提交厂商的报告稿见
> [report/okx-submission-draft.md](report/okx-submission-draft.md)。
> 使用相关 SDK 的集成方建议先自查签名验证是否绑定公钥与地址。

## 两项主要候选

| # | 候选 | 影响面 | 暂估等级 | 证据状态 |
|---|---|---|---|---|
| 1 | [go-wallet-sdk 签名验证不绑定公钥与地址，BIP322 P2PKH 分支无条件通过](findings/01-go-wallet-sdk-sign-message-verification.md) | 使用 SDK 做签名登录 / 所有权证明 / 提币确认的集成方 | High（集成方据此放行资产时为 Critical 语境） | **PoC 已实跑确认**（2026-12-30） |
| 2 | [Android 生产包导出无权限保护的调试 Activity](findings/02-android-exported-debug-activities.md) | OKX Wallet Android 6.190.0 样本 | Low，KYC mock 若可冒充真实流程可上探 Medium | 清单 + 静态抽查；未做真机 PoC，未排除基类门控 |

## 审计范围

### 1. SDK / desktop / WalletConnect 公开代码

- 主审 `okx/go-wallet-sdk`，浅克隆 HEAD
  `89c5153f4669b0d81658b37bae902b62d495d574`（2026-09-29）。
- 对照 `okx/js-wallet-sdk`；OKX Connect 未找到公开源码仓，
  WalletConnect 会话处理在闭源 App 内，公开代码层无可审对象。
- 本轮只做静态文本阅读，未运行 `build.sh` / `go test` / npm 安装，
  未导入 SDK 代码做 rig。文中地址与公钥取自仓库自带测试向量，
  未使用主网资金或真实助记词。

### 2. Android 移动端公开面

- 样本来自官方下载页对应的静态包，`com.okx.wallet`，
  versionName `6.190.0`、versionCode `734374`。
- APK 大小 352,278,720 字节，SHA-256
  `3c84177bf57b684efd1aeda7328230b1d6a19cf3df897eb2418272dfff253640`。
- 方法为二进制 AXML/arsc 解析、dex 字符串扫描与定向抽类，
  未做全量反编译、未做真机运行时验证。
- 官网直装渠道版本可能落后于应用商店渠道；结论只对该样本成立，
  新版需复核导出组件是否仍存在。

## 附录

- [其他存活候选、已杀候选与未测边界](appendix/additional-candidates-and-killed.md)

## 后续清单

- [x] 在隔离环境实跑 SDK PoC 并保存原始输出（含对照组）
- [ ] 真机/模拟器验证两个导出调试 Activity，排除基类统一门控
- [ ] 复核当前商店版 Android 是否仍含导出调试页
- [ ] 通过官方渠道提交并记录披露时间线
- [ ] 记录厂商响应与修复版本，更新本仓库状态
