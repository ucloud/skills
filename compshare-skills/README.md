# compshare-skills

面向 [**优云智算 CompShare**](https://www.compshare.cn) 平台的 skill 集合。

## 包含的 skill

- [`compshare-docs`](./compshare-docs)：引导 AI 通过本地文档仓库回答 CompShare 平台问题（API / 操作指南 / 账户 / 模型服务），避免凭印象给出错误的 Action / 参数 / 步骤。文档源：[BennielAllan/compshare-docs](https://github.com/BennielAllan/compshare-docs)。

真实 API 调用由本仓库的 [`ucloud-cli`](../ucloud-cli) skill 通过 `ucloud api --local-file` 完成（CompShare profile 用 `--base-url https://api.compshare.cn/` 创建）。

## 使用示例

**推荐模型**：`deepseek-v4-flash`

> 帮我看下优云都开了哪些实例?

![list instances example](./docs/images/example-list-instances.png)

> 帮我关下 uhost-1qv4lgsgmfaa, 已经没什么用了

![stop instance example](./docs/images/example-stop-instance.png)

其他提示词示例：

> CompShare 的 V100S 实例支持哪几种 CPU/内存配置？
>
> CreateCompShareInstance 的必填参数有哪些？
>
> 错误码 16005 是什么意思？
>
> 在 CompShare 乌兰察布给我开一台 V100S×1、10C/64G 的实例，镜像用 Ubuntu 22.04
>
> 销毁 uhost-1qv4lgsgmfaa，磁盘也一起释放
>
> 列一下乌兰察布有哪些 V100S 规格可用
