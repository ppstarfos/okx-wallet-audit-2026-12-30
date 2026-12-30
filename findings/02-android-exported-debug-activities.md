# 02 — Android 生产包导出无权限保护的调试 Activity

**暂估等级：** Low；KYC mock 若能冒充真实合规流程，可上探 Medium
**状态：** 静态审计存活候选，未做真机 PoC，未排除基类统一门控，未向厂商提交
**对象：** OKX Wallet Android `com.okx.wallet` 6.190.0（versionCode 734374）官方静态包样本

## 摘要

生产包清单中有三个无权限保护、`exported=true` 且未设 `enabled=false`
的调试/测试 Activity，`onCreate` 抽查未见调试门控（基类是否统一拦截
尚未证实）。其中两个构成一组“生产包导出调试工具”候选：

### 2.1 KYC Compliance Mock Tool

`com.okinc.ok_kyc_debug.CompliancePagePreviewActivity`

- 标题字符串即 “KYC Compliance Mock Tool”。
- `onCreate` 读取外部 Intent 的 `extra_json`、`extra_json_file`
  （逗号分隔的多个文件路径，逐个以 OKX 应用身份 `File(path).readText()`
  读文件）、`extra_auto_preview`（布尔，自动打开预览），把喂入的 JSON
  当作合规接口 mock 响应并启动 KYC 合规页预览。
- 任意第三方应用可用显式 Intent 拉起，喂伪造的合规响应并自动预览，
  可用于在真钱包内伪造 KYC/合规流程界面做社工；`extra_json_file`
  还让外部指定路径、由钱包进程读文件再解析展示。
- 待验证：能否读到应用私有目录文件、预览页与真实流程的区分度。

### 2.2 WsDebugPanel

`com.okinc.common.wsdebug.OKWsDebugEngineActivity`

- `onCreate` 读取 `extra_engine_mode` 并应用（模式枚举
  MOBILE / PURE_NATIVE / PURE_RUST）；面板可切换 WS 引擎与 rollout
  开关、applyTestMode，并触发 testWsReconnect / testWsPublic /
  testWsPrivate（private 测试用空 JWT，代码自注服务端鉴权会失败）。
- 任意应用可拉起调试面板并预置引擎模式，属调试面暴露加可被外部
  改变运行模式；实际危害（行情/连接降级、DoS）需真机验证。

### 2.3 同类暴露佐证（不单独成候选）

`com.okinc.planet.widget.chart.ChartTestActivity` 只有
“Chart Test Cases”图表测试页，无敏感动作，仅作同类暴露佐证。

## 样本与方法

- 来源：官方下载页 `https://web3.okx.com/download` 对应的官方静态包，
  2026-12-30 抓取。大小 352,278,720 字节，SHA-256
  `3c84177bf57b684efd1aeda7328230b1d6a19cf3df897eb2418272dfff253640`。
- 包名 `com.okx.wallet`，minSdk 24、targetSdk 36；组件总数 678，
  `exported=true` 共 32 个。
- 方法：自写二进制 AXML/arsc 解析、dex 字符串扫描、定向抽类；
  未做全量反编译，混淆后的方法名不可读。
- 响应 Last-Modified 为 2026-09-29，官网直装渠道版本落后于应用
  商店渠道；结论只对 6.190.0 样本成立，新版需复核。

## 待验证（解锁条件）

- [ ] 真机/模拟器安装 6.190.0（或更新版复核），用 adb/测试应用以
      显式 Intent 拉起两页，验证 extra 是否生效
- [ ] 排除基类统一调试门控
- [ ] 验证 `extra_json_file` 的可读路径范围与预览页的真实流程区分度
- [ ] 验证 WS 引擎模式被外部预置后的实际影响

## 修复建议

- 调试/测试 Activity 不进入生产包，或在生产构建中设
  `exported=false` / `enabled=false`。
- 如必须保留，加签名级权限保护，并在入口校验调用方与构建类型。
- `extra_json_file` 类“外部指定路径、应用身份读文件”的参数不应
  出现在任何可导出组件中。
