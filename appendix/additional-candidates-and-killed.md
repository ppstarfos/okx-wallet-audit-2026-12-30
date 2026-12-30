# 附录 — 其他存活候选、已杀候选与未测边界

本页保留两轮审计中未列为主要候选的内容，避免整理时丢失证据与
“已查过、不要重复查”的结论。等级与状态均为审计当时判断。

## SDK：其他存活候选

### OKXSDK-3（待证影响）Solana 额外签名者由公开参数确定性派生

`coins/solana/sol.go` 中 `DecodeAndMultiSign` 对 unsignedTx JSON 里的
每个 bizId，以 `bip39.NewSeed(bizType, bizId)` 前 32 字节派生 ed25519
私钥作为额外签名者。测试向量中 bizType 为业务类型字符串、bizId 为
时间戳形态；若两者公开或可猜，任何人可离线派生同一私钥。未证部分是
该额外账户在真实流程中的权限与余额，也可能是用后即弃的零余额临时
账户。提交前需补链上角色与可达资产证据，否则大概率被判 design/info。

### OKXSDK-4（低-中）panic 型 DoS 清单

多处畸形输入可直达切片/类型断言且无 recover，攻击者可控输入能崩溃
集成方进程，涉及 Tron、Cardano、Bitcoin PSBT、Aptos multiEd25519、
Ethereum EIP-1559/EIP-7702 等路径。单独价值低，适合作为 hardening
清单并入主报告。Aptos multiEd25519 另有 `SignaturesRequired=0` 时
恒真、忽略 bitmap 导致签名与公钥错位假阴性的问题。

### OKXSDK-5（低）签名 API 参数被静默忽略/丢弃

- Tron `SignTypedMessage` 忽略入参 `addPrefix`、`version`，恒按
  (true, 2) 签名。
- Ethereum `GenerateEIP1559Tx` 重建交易时丢弃 AccessList，签名哈希
  与原 unsigned 不一致。
- `GenTxWithSig` 对 chainId/r/s/v 解析失败静默以 nil/0 继续组装；
  `GenLegacyTxWithSig` 原地改写传入的 chainID 且不归一 v=27/28。
- EIP-7702 `CheckAuthList` 只查非空：地址长度、chainId=0（任意链，
  跨链重放面）、YParity、R/S 范围与 high-s 均不拦；`SignAuthorization`
  本身零校验。需调用方场景配合，定低-中。

## SDK：已杀候选

- **密钥派生/存储/熵：** SDK 无存储层、无网络调用，熵走 `crypto/rand`；
  残余均为上游/设计类问题，不构成可索赔漏洞。
- **EIP-712 哈希：** 2026-05 加固后基本完整；残余为调用方契约面问题。
- **PSBT sighash：** 有白名单，`Single|AnyoneCanPay` 是 Ordinals 上架
  流程的预期语义；盲签 PSBT 属调用方契约。
- **地址校验：** ETH 不验 EIP-55 checksum 单独不赔；BTC 校验正常。
- **desktop / WalletConnect / Connect：** 无公开源码或不在资产表内，
  公开代码层无可审对象；本轮不对这三面下“无漏洞”结论。

## Android：已杀候选与姿态项

- **备份规则：** 云备份与全量备份排除清单完整（keys、WalletConnect
  密钥库、wallet.db、security storage 等）；设备间传输只排除两项，
  属用户主动换机迁移的设计取舍。
- **Deeplink：** SchemeActivity 有 `sanitizeIntent` 清洗层；App Link
  路径范围有限；`okx://app/*` 未在清单层暴露给外部，任意 URL 打开
  WebView 的链不成立。`eth_sign` 有明确守卫字符串，盲签被主动收紧。
- **SignatureVerificationService：** 受签名级权限保护，第三方拿不到。
- **FileProvider：** 全部 `exported=false`，主 Provider 路径窄。
- **硬编码秘密扫描：** 仅命中疑似加密库解析常量的 PEM 头字符串，
  其余模式零命中。
- **姿态项（单独不构成漏洞）：** `allowBackup=true`、
  `cleartextTrafficPermitted=true`、权限面宽（悬浮窗、安装包、
  全量包查询、后台定位、通讯录、日历、录音、相机、蓝牙等）。

## 未测边界（不算零）

- WalletConnect / TonConnect 签名确认弹窗的展示质量。
- DApp 浏览器 JS 桥的容器隔离与 origin 校验；通用 WebView 打开
  任意页时是否带桥；随包发布的 JSBridge 测试页能否被外部 deeplink
  载入并触达桥。
- SSL 错误处理是否存在 proceed 放行（静态层无证据）。
- 调试 Activity 的基类门控、商店新版（>6.190.0）是否仍含导出页。
