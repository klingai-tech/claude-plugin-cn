# 可灵 AI 国内版（Kling AI CN）Claude 插件

在 Claude、Claude Code 与 Claude Duet 中通过自然语言调用 **可灵 AI 国内版（`https://klingai.com/mcp/plugin`）** 官方远程 MCP 服务（Streamable HTTP + OAuth 2.1 DCR 浏览器授权，无需本地密钥）。

> 如使用国际版账号（`kling.ai`），请选择国际版插件 [klingai-tech/claude-plugin](https://github.com/klingai-tech/claude-plugin)。国内版与国际版的账号、灵感值和任务彼此独立。

## 核心能力（含可灵 4.5 Preview）

- **可灵 4.5 Preview（`kling-video-v4_5_preview`）**：支持 3–45 秒单镜头多景别连续视频生成、长文本提示词理解、480p 快速草稿预览，以及通过 `draft_to_final_video` 一键升级为 1080p 高清成片（具体模型规格与可用参数以实时 `who_am_i` 返回为准）。
- **可灵 4.0 全能参考与主体库（Elements）**：通过 `omni_ref_video` 与 `element_create` / `element_list` / `element_get` 在多镜头中稳定保持角色与物品外观一致。
- **图片生成与编辑（`text_to_image` / `image_to_image`）**：支持海报、产品摄影、人物肖像与组图概念设计。
- **可灵 Audio 1.0**：支持旁白、背景音乐与音效生成、音色管理与编辑。
- **动作控制（`motion_control`）**：结合主体参考图与动作库/参考视频驱动精准动态。

## 安装与授权

在 Claude Code 中运行一步安装命令（支持 Claude Code 2.1.275 及以上版本）：

```bash
/plugin install kling-ai-cn --marketplace klingai-tech/claude-plugin-cn
```

1. 通过 Claude 插件市场或以上命令安装后，在连接器面板点击 **Connect**（或在 Claude Code 中运行 `/mcp` → `kling-ai` → **Authenticate**）。
2. 在浏览器中使用可灵国内版账号（`klingai.com`）完成 OAuth 授权。
3. 发送测试提示词：**“帮我查看当前可灵账号、可用模型和灵感值余额。”**（只读查询不消耗灵感值；所有计费生成前均需确认参数）。

## 数据与合规说明

- 提交生成、上传或主体管理请求时，您的提示词与所选媒体将由 `https://klingai.com/mcp/plugin` 远程处理，并消耗您个人可灵国内版账号中的灵感值；结果链接有效期为 **24 小时**。
- 官方 MCP 文档：[可灵 MCP & CLI 使用指南（国内版）](https://klingai.com/app/mcp/guide)
- 隐私政策：[https://klingai.com/docs/privacy-policy](https://klingai.com/docs/privacy-policy)
- 服务条款：[https://klingai.com/docs/user-policy](https://klingai.com/docs/user-policy)
- 技术支持：`support.cn@klingai.com` · 源代码仓库：[klingai-tech/claude-plugin-cn](https://github.com/klingai-tech/claude-plugin-cn)
