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

## 第 1 步：归类

按下表确定一级目录（必要时读 `/tmp/compshare-docs/pages/_meta.json` 复核）：

| 用户意图 | 目录 |
|---------|------|
| API / 接口 / Action 名 | `gpus/` |
| 创建/登录/磁盘/防火墙/镜像/计费 操作 | `operation/` |
| 账号 / 账单 / 团队管理 | `uaccount/` |
| 模型 API 服务（modelverse） | `modelverse/` |
| 平台介绍 / 产品概念 / 会员 | `overview/` |
| 服务协议 / SLA | `serviceagreement/` |

概念性问题（如"有几种镜像类型"）优先 `operation/`，API 细节在 `gpus/`，必要时两边都看。

## 第 2 步：定位文件

读 `pages/<category>/_meta.json`：键是叶子文件 → 直接 Read `<key>.md(x)`；键是子目录 → 再读一层 `_meta.json`。

**命名规律**：`gpus/<sub>/<key>.md` 的 `<key>` 全小写 ↔ ActionName PascalCase（`createcompshareinstance` ↔ `CreateCompShareInstance`）。

**典型路径速查**（命中后直接 Read，不要 `ls` 验证）：

| 用户问题 | 路径 |
|---------|------|
| 创建 GPU 实例 API | `gpus/instance/createcompshareinstance.md` |
| 列实例 / 查实例 API | `gpus/instance/describecompshareinstance.md` |
| 可用机型规格 API | `gpus/instance/describeavailablecompshareinstancetypes.md` |
| 可用区列表 API | `gpus/instance/describecomparesupportzone.md` |
| 错误码 | `gpus/compshareerrorcode.md` |
| API 接口范例 | `gpus/operationexample.md` |
| 怎么登录实例 | `operation/gpu/logininstance.md` |
| 怎么创建实例（控制台） | `operation/gpu/createresources.md` |
| 抢占式实例 | `operation/gpuspot/gpuspot.md` |
| 镜像类型概念 | `operation/image/imagecommunity.md` |

候选 >1 → 列 2-3 条让用户选；找不到 → 告知"在 `pages/<category>/` 下没找到"，列同目录候选给用户挑。

## 第 3 步：读文件提取

**API 文档** (`gpus/<sub>/<action>.md`)：ActionName → 接口说明 / 使用限制 → 请求参数表（名称/类型/必填）→ GPU 类型列表（如有）→ 响应参数 → 请求/响应示例。

**操作指南** (`operation/`)：按 `##` 小节复述；截图链接说"详见控制台截图"，不复述 URL。

**多 Action 候选歧义**：口语化请求（"看看我的镜像""查我的实例"）常对应多 Action。例如镜像查询 6 个：`DescribeCompShareImages / DescribeCompShareCustomImages / DescribeFavoriteImages / DescribeSelfCommunityImages / DescribeCompShareSharingImages / DescribeCommunityImages`。**禁止瞎挑**，先列候选反问（"自制 / 收藏 / 发布到社区 / 别人共享 / 平台官方 — 你想看哪种？"）。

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

**常见错误码**：`171 Signature VerifyAC Error` → AK/SK 错或 endpoint 错（去 https://console.compshare.cn/uaccount/api_manage 核对）。其他错误码查 `gpus/compshareerrorcode.md`。
