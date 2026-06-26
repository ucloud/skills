---
name: compshare-docs
description: 当用户明确提及 CompShare / 优云智算 / 算力共享平台 / api.compshare.cn 或询问 CompShare 平台的具体 API、GPU 实例操作、镜像、账户账单、模型服务（modelverse）等问题时使用。覆盖 CompShare 全部产品文档（API/操作指南/账户/模型服务/概览/协议）。普通 UCloud 产品（UHost/ULB/UDB 等非 CompShare）的问题不触发。真实 API 调用由 `ucloud-cli` skill 执行，本 skill 负责查文档、确认参数、组装 payload。
---

# CompShare（优云智算）文档查询

引导 AI 通过本地文档仓库回答 CompShare 问题，避免凭印象给出错误的 Action / 参数 / 步骤。

## 第 0 步：同步文档仓库

```bash
REPO=/tmp/compshare-docs
STAMP=$REPO/.last_pull
if [ ! -d "$REPO" ]; then
  git clone --depth 1 https://github.com/BennielAllan/compshare-docs.git "$REPO" && touch "$STAMP"
elif [ ! -f "$STAMP" ] || [ $(($(date +%s) - $(stat -f %m "$STAMP" 2>/dev/null || stat -c %Y "$STAMP"))) -gt 86400 ]; then
  git -C "$REPO" pull --ff-only && touch "$STAMP"
else
  echo "compshare-docs is fresh, skip pull."
fi
```

失败时 `rm -rf /tmp/compshare-docs` 重跑；仍失败 → 如实告知用户错误 + 仓库地址，**不要凭记忆作答**。

## 第 1 步：通过 README 找文件

```
Read /tmp/compshare-docs/README.md
```

README 是带层级 TOC 的导航源（6 大类，含 `<key>.md` ↔ ActionName 命名规律说明）。按用户意图扫对应 section，点链接直接 Read 目标 `.md`——**不要 `ls` 验证**，README 是文档维护方维护的真相源。

- **候选 >1**：口语化请求常对应多 Action（如"看看我的镜像"对应 6 个 `Describe*Image*`：自制 / 收藏 / 发布到社区 / 别人共享 / 平台官方 / 社区库）。**禁止瞎挑**，先列 2-3 条候选让用户选
- **没找到**：告知"在 README 里没找到 `<关键词>` 相关条目"，按用户意图列同类候选

## 第 2 步：读文件提取

**API 文档** (`pages/gpus/<sub>/<action>.md`)：ActionName → 接口说明 / 使用限制 → 请求参数表（名称/类型/必填）→ GPU 类型列表（如有）→ 响应参数 → 请求/响应示例。

**操作指南** (`pages/operation/`)：按 `##` 小节复述；截图链接说"详见控制台截图"，不复述 URL。

## 反幻觉规则

1. **Action 名、参数名、字段值必须来自实际读过的文档**——文档里没有的硬约束（GPU 型号、CPU/内存合法组合）说"文档里没有"，不要编线性规律
2. **文档说"通过 XxxAction API 查询"** 的精确值（如 V100S 各卡数合法组合需调 `DescribeAvailableCompShareInstanceTypes`）→ 引导用户调 API，不要从表头最大值反推
3. **响应示例中的可用区/规格数据** 是历史快照——明确告诉用户"这是示例，实时数据需调 API"

## 真实 API 调用：交给 ucloud-cli skill

本 skill 只查文档、确认参数。真实调用走 `ucloud-cli` skill 的 `ucloud api --local-file` 路径。

### 第 1 步：发现 CompShare profile

```bash
ucloud config list 2>/dev/null
```

找 `BaseURL` 列含 `compshare` 的行（`Active=true` 即当前 active）。按数量分支：

- **0 个**：用户首次使用，走第 2 步建 profile
- **1 个 + Active=true**：直接用
- **1 个 + Active=false**：调用前 `ucloud config --profile <name> --active true` 切 active
- **N 个**：**必须反问用户**用哪个，不要凭名字猜——**即使其中一个已 Active=true 也不可自动用**（多 profile 说明用户至少有不同意图，费用 / 数据差别可能很大）。选完后同上切 active

⚠ 若某行 `Profile` 有名字但 `BaseURL` 列为空，说明是非 `ucloud config add` 写的 schema（手工 JSON 或老工具），CLI 读不了——告知用户用第 2 步同名重建覆盖（`ucloud config add` 会 upsert）。

### 第 2 步：profile 准备（仅 0 个时执行）

向用户索取 3 项（**全部必须问，不要默认 / 不要拍脑袋**）：

1. **profile 名称**：用户自定义（如 `myaccount`、`team-a`）。**不要默认 `compshare` / `compshare-prod` 等本文档示例中出现过的名字**——那些只是示例，不是模板
2. **PublicKey**
3. **PrivateKey**

AK/SK 取自 **CompShare 控制台**（非 UCloud 控制台）的 API 密钥管理页：**https://console.compshare.cn/uaccount/api_manage** 。引导用户打开链接复制。

```bash
ucloud config add \
  --profile <用户给的名字> \
  --public-key <CompShare-PublicKey> \
  --private-key <CompShare-PrivateKey> \
  --base-url https://api.compshare.cn/ \
  --active true
```

⚠ **必须 `--active true`**：CLI 的 `-p` 只切 credentials 不切 `base_url`，非 active 即使 `-p` 也会签名 171 失败。若覆盖了用户原 UCloud profile，告知："`<name>` 现在是默认，要用 UCloud 时 `ucloud config --profile <ucloud-name> --active true` 切回。"

### 第 3 步：调用

JSON 只放 Action 和业务参数，CLI 自动加 PublicKey / Signature：

```bash
echo '{"Action":"<ActionName>", ...}' > /tmp/req.json
ucloud api --local-file /tmp/req.json
```

**调用约定**：

| 操作类型 | 衔接 |
|---|---|
| 读类（Describe / List / Get） | 自动调用 |
| 写类（Create / Modify / Stop / Reboot / Reset / Terminate / Delete / Release） | 若文档"使用限制"段有前置状态要求（如 Terminate 需 Stopped）→ **先调对应 Describe 自动验证**；然后复述要做的事 → 等用户确认才调用 |

**实例 ID 歧义**：`uhost-xxx` 在 UCloud UHost 和 CompShare 格式相同。用户提供 `uhost-xxx` 但没说明平台 → **必须反问**，选错 profile 会拿到错账号数据。

**常见错误码**：`171 Signature VerifyAC Error` → AK/SK 错或 endpoint 错（去 https://console.compshare.cn/uaccount/api_manage 核对）。其他错误码查 `pages/gpus/compshareerrorcode.md`。
