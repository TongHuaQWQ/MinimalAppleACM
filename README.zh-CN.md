# MinimalAppleACM

面向无 Apple SEP 安全隔区硬件的 UniXNU ARM64 平台的极简软件版 `AppleCredentialManager` IOKit 驱动。

通过启动参数 `acm=3` 启用（默认 `acm=0` 或未传时完全关闭、零 IORegistry 占用）。

> English documentation: [README.md](README.md)

---

## 1. 背景与动机

在非 Apple Silicon 的 ARM64 平台上通过 UniXNU 运行 macOS 时，苹果原厂 `AppleCredentialManager.kext` 因强依赖 `AppleSEPManager` 与 `IOSlaveProcessor` 而无法预链接进内核。缺失该驱动会导致 `coreauthd` 持续报错：

```text
coreauthd: [com.apple.LocalAuthentication:ACM] ACMContextCreateWithFlags rc=-5.
```

虽然终端 `sudo` 仍可通过 `opendirectoryd` 的 ShadowHash 正常鉴权，但所有依赖 `LocalAuthentication` 的图形化高权限授权弹窗（如系统设置「隐私与安全性 → 允许任何来源」、Gatekeeper 放行等）均无法完成。

`MinimalAppleACM` 以零硬件依赖、纯 C 状态机 + 延迟注册 IOKit 驱动的方式，实现了 `coreauthd`、`LocalAuthentication` 与 `authd` 所需的最小命令集。

---

## 2. 安全边界与护栏

- **非硬件 SEP**：上下文数据与传输种子仅保存在内核内存中，不提供硬件数据保护、SecureToken 或生物识别。
- **不绕过真实密码校验**：`cmd=0x03` 严格 Fail-Closed（返回 `satisfied=0` 与叶节点凭据需求），最终密码哈希仍由 `authd` → `authorizationhost` → `opendirectoryd`（PAM / ShadowHash）完成校验。
- **四档 boot-arg 门控（`acm=0|1|2|3`）**：
  - `0`（默认）：不触发 `__GLOBAL__sub_I_MinimalAppleACM.cpp`，零元类注册、零 IORegistry 占用；
  - `1`：以隔离节点名 `"MinimalAppleACM"` 注册，供本地用户态测试工具验证；
  - `2`：以 `"AppleCredentialManager"` 发布，仅将命令持久化到 `MinimalACMAudit` / `MinimalACMStats` 属性，所有命令均返回 `kIOReturnUnsupported`；
  - `3`：在审计基础上按已实证协议响应最小命令集，未实现命令保持 Fail-Closed。

---

## 3. 宿主单元测试

无需真机或交叉工具链，在 Linux / macOS 宿主上直接运行：

```sh
cc -std=c11 -Wall -Wextra -Werror \
   -I. tests/minimal_acm_host_test.c MinimalAppleACMRegistry.c \
   -o /tmp/minimal_acm_host_test && /tmp/minimal_acm_host_test
```

预期输出：

```text
minimal_acm_host_test: ALL PASSED (sizeof(MinimalACMCommandHeader)=8)
```

---

## 4. 真机实证摘要

在 Xiaomi Pad 7（`uke`, SM7675）/ UniXNU macOS 27.3（`26C5035r`）上实测通过：
- `LAContext` 跨进程凭据往返（`setCredential(-5)` → `externalizedContext` → `initWithExternalizedContext:` → `credentialOfType(-5)`）100% 无损还原，`coreauthd` 全程零崩溃；
- 系统设置「隐私与安全性 → 允许任何来源」连续故意输错 2 次密码（30 次 `cmd=0x04` 全部返回 `ok` → `err=-7`，`setCredential:0` 干净擦除旧密码槽）后第 3 次输入正确密码一次通过，`spctl --status` 成功切换为 `assessments disabled`。
