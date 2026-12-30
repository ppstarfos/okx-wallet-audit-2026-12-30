# PoC 实跑结果（2026-12-30）

## 环境

- 对象：`okx/go-wallet-sdk`，浅克隆 HEAD
  `89c5153f4669b0d81658b37bae902b62d495d574`（与审计时一致）
- 工具链：Go 1.23.12 linux/amd64
- 运行方式：沙箱内运行（无网络、只读源码），依赖预先下载到本地模块缓存
- 密钥与地址：全部使用仓库自带测试向量，未使用真实资金或真实私钥
- PoC 代码：[poc_bip322_test.go](poc_bip322_test.go)，放入克隆仓
  `coins/bitcoin/` 目录后运行

## 命令

```bash
go test -run TestPoCBip322Verification -v -count=1 .
# 工作目录：go-wallet-sdk/coins/bitcoin
```

## 原始输出

```text
=== RUN   TestPoCBip322Verification
attackerPub=0357bbb2d4a9cb8a2357633f201b9c518c2795ded682b7913c6beef3fe23bd6d2f
victimPub=02c7f12003196442943d8588e01aee840423cc54fc1521526a3b85c2b0cbd58872
CASE1 p2pkh garbage-sig err=<nil>
CASE1b p2pkh garbage-sig attacker-pub err=<nil>
CASE2 segwit garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE3 taproot garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE4 segwit attacker-key victim-addr err=<nil>
CASE5 taproot attacker-key victim-addr err=<nil>
--- PASS: TestPoCBip322Verification (0.01s)
PASS
ok  	github.com/okx/go-wallet-sdk/coins/bitcoin	0.012s
```

## 结论

| 用例 | 结果 | 说明 |
|---|---|---|
| CASE1 | `err=<nil>` | 垃圾签名 `AAAA` + legacy（P2PKH）地址，验证通过。**伪造确认。** |
| CASE1b | `err=<nil>` | 换成无关的攻击者公钥，同样通过。签名与公钥均未被校验。 |
| CASE2 | panic | 垃圾签名 + SegWit 地址不返回错误，而是下标越界 panic（`message.go` witness 访问处）。对照组未通过，但暴露 panic 型 DoS。 |
| CASE3 | panic | 垃圾签名 + Taproot 地址同样 panic。 |
| CASE4 | `err=<nil>` | 攻击者用自有密钥为受害者 SegWit 地址组装 witness，验证通过。**冒充确认**（公钥与地址未绑定）。 |
| CASE5 | `err=<nil>` | 攻击者用自有密钥冒充受害者 Taproot 地址，验证通过。**冒充确认。** |

静态审计的主要候选（SDK-1）已由实跑确认：P2PKH 无条件通过、
SegWit/Taproot 不绑定公钥与地址。另新增一条实测证据：畸形签名会让
SegWit/Taproot 验证 panic 而非返回错误。

Android 导出调试 Activity 候选（02）仍未做真机验证，不在本 PoC 范围内。
