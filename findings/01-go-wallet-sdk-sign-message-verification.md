# 01 — go-wallet-sdk 签名验证不绑定公钥与地址

**暂估等级：** High；若集成方据此放行资产，则为 Critical 语境
**状态：** PoC 已于 2026-12-30 实跑确认（见 ../poc/RESULTS.md），未向厂商提交
**对象：** `okx/go-wallet-sdk` HEAD `89c5153f4669b0d81658b37bae902b62d495d574`

## 摘要

Bitcoin BIP322 验证入口 `VerifySimpleForBip0322`
（`coins/bitcoin/message.go`，经 `VerifyMessage(..., signType="bip322", ...)`
暴露）存在两类问题：

1. **P2PKH（legacy `1...` 地址）分支无条件通过。** 到达该分支前只校验
   地址能解出脚本、传入公钥是合法公钥 hex、签名是合法 base64；
   签名内容从未被验证，公钥与地址也从未绑定。任意 base64 内容
   加任意合法公钥 hex 加目标 legacy 地址，即返回验证成功。
2. **SegWit / P2SH / Taproot 分支不绑定公钥与地址。** sighash 的
   scriptCode / tweaked key 由调用方传入的公钥现算，witness 中的公钥
   只与传入公钥比对，全程未调用同文件已有的 `CheckAddr(pub, address, network)`
   （legacy `VerifyMessage` 路径使用了该函数，BIP322 路径没有）。
   攻击者用自己的密钥对、目标地址和自己的公钥即可组装出能通过验证的
   witness——证明的是“攻击者持有攻击者密钥”，却被记为目标地址的签名。

同类绑定缺失也出现在另外两条链的验证 API 中，可并入同一报告：

- **Cardano**（`coins/cardano/message.go` 的 `VerifyMessage`）：校验 COSE
  protected header 中的 address 与传入 address 一致、payload 与 message
  一致、签名对传入 publicKey 有效；但不校验 publicKey 的 credential hash
  是否等于该地址的 payment/stake credential。
- **TON**（`coins/ton/connect.go` 的 `VerifySignProof`）：proof 消息包含
  addr，但只验 `ed25519.Verify(pub, msg, sign)`，不校验 pub 派生的钱包
  地址（版本 / subwallet / state-init）是否等于 addr；API 也未提供
  timestamp 新鲜度与 domain 期望值参数，集成方容易漏检。

## 影响

任何用该 SDK 做“签名登录 / 所有权证明 / 提币确认”的集成方都可能受影响：
legacy 地址可在无密钥情况下伪造验证结果，SegWit/Taproot、Cardano、TON
地址可被攻击者用自有密钥冒充。前提是集成方把 address、publicKey、
signature 作为用户提交的输入并信任验证函数的返回值——这正是典型登录流
的形态。若调用方传入的是可信公钥，P2PKH 无条件通过分支依然成立。

## 证据（静态）

P2PKH 分支（`coins/bitcoin/message.go` 约 957–959 行）：

```go
} else if txscript.IsPayToPubKeyHash(prevPkScript) {
    // todo
    return nil
}
```

SegWit/P2SH 分支（约 960–985 行）以传入公钥现算
`PayToPubKeyHashScript(Hash160(publicKeyBs))`；Taproot 分支
（约 936–956 行）以传入公钥现算 tweaked key；两处均无地址绑定校验。

JS 版对照（范围外，仅用于去重）：`js-wallet-sdk` 的 BIP322
`verifySimple` 同样以传入公钥现算 tweak/script、未见与地址绑定校验，
但没有 P2PKH 无条件通过分支。即 P2PKH 桩是 Go 版独有，绑定问题是
两版共有的设计缺陷；索赔资产只写 go 版。

## PoC（已实跑确认）

以下用例使用仓库自带测试向量，2026-12-30 已在沙箱实跑：
`err = <nil>`，伪造通过。完整用例与原始输出见
[../poc/RESULTS.md](../poc/RESULTS.md)，攻击者自有密钥冒充
SegWit/Taproot 地址同样通过，垃圾签名打 SegWit/Taproot 则 panic。

```go
err := bitcoin.VerifyMessage(
    "AAAA", "", "Hello World",
    "024f1bd355a61ec33cabdb7251f050fcbd922bbd0fae48743fe925b0b324493c77", // 仓库测试公钥
    "1LrCJN5FVSNinDvqYtRHeEVnf6Dt5e8HUz",                                  // 仓库测试 legacy 地址
    "bip322", &chaincfg.MainNetParams)
fmt.Println("err =", err) // 预期 <nil>
```

对照组：同一垃圾签名换 `bc1q` / `bc1p` 地址应报错；修复后三类地址
都应报错，且 SegWit/Taproot 补上地址绑定后，攻击者自有密钥的签名
应被拒绝。

## 修复建议

- 删除 P2PKH 无条件通过分支，按 BIP322 规范完整验证签名；
  未实现时应返回明确错误，而不是成功。
- 所有地址类型在验证前先绑定公钥与地址（Bitcoin 用已有 `CheckAddr`；
  Cardano 校验 credential hash；TON 校验 pub 派生地址与 addr 一致）。
- TON proof API 增加 timestamp 新鲜度与 domain 期望值校验参数。
- 为“垃圾签名”“自有密钥冒充他人地址”补回归测试，覆盖每种地址类型。

## 去重风险

公开检索未见 go-wallet-sdk 的直接 CVE/advisory；但 sign-message 类
缺陷已有他人自述 duplicate 的记录，这是本候选最大的去重风险，
提交时应如实说明并以 P2PKH 无条件通过这一 Go 版独有分支为核心。
