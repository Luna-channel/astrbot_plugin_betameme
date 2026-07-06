# BetaMeme · 表情包插件 for AstrBot

> **作者**：柯尔  
> **版本**：v0.1.0

BetaMeme 是一个配置驱动的 AstrBot 表情包插件。它可以按“情绪”管理表情包，并让 AI 在回复中通过 `{memes:情绪}` 占位符自动发送对应表情包。

---

## 功能介绍

- 按情绪分类管理表情包，例如 `高兴`、`悲伤`、`生气`。
- 支持在聊天中添加、查看、删除表情包。
- 支持 AI 使用 `{memes:高兴}` 或 `{meme:高兴}` 触发表情包。
- 支持自定义情绪映射，例如 `困惑 -> confused`。
- 内置默认表情包，可恢复或清理。

---

## 快速上手

1. **查看已有情绪**

   ```text
   /betameme emotion list
   ```

   如果需要新增分类，先添加情绪映射：

   ```text
   /betameme emotion add 困惑 confused
   ```

2. **添加表情包到已有情绪**

   ```text
   /betameme add 高兴
   ```

   `高兴` 需要是已经存在的情绪映射。发送指令后，在 30 秒内发送图片，插件会保存到该情绪对应的目录中，例如 `高兴 -> happy` 会保存到 `happy` 目录。

   完成后可发送：

   ```text
   /betameme finish
   ```

3. **让 AI 使用表情包**

   AI 回复中出现以下内容时，插件会自动替换为对应表情包：

   ```text
   {memes:高兴}
   ```

---

## 指令一览

| 指令 | 说明 |
|---|---|
| `/betamemes` | 检查插件是否启用 |
| `/betameme help` | 显示帮助 |
| `/betameme add <情绪>` | 添加表情包到已有情绪对应目录 |
| `/betameme finish` | 结束添加模式 |
| `/betameme list <情绪>` | 查看某个情绪下的表情包文件 |
| `/betameme show <情绪> <文件名>` | 发送指定表情包 |
| `/betameme del <情绪> <文件名>` | 删除指定表情包 |
| `/betameme emotion list` | 查看情绪映射 |
| `/betameme emotion add <情绪> <目录名>` | 添加情绪映射 |
| `/betameme emotion del <情绪>` | 删除情绪映射，不删除图片 |
| `/betameme default restore` | 恢复缺失的默认表情包 |
| `/betameme default delete` | 删除插件导入的默认表情包 |
| `/betameme reload` | 重新加载配置 |

---

## 默认情绪

| 情绪 | 目录 |
|---|---|
| 高兴 | happy |
| 悲伤 | sad |
| 生气 | angry |
| 震惊 | surprise |
| 打招呼 | hello |
| 嘲讽 | taunt |
| 无奈 | resigned |
| 害怕 | fear |
| 厌恶 | disgust |
| 思考 | thinking |
| 拜托 | please |

实际可用情绪以 `/betameme emotion list` 为准。

---

## 配置说明

在 AstrBot WebUI 插件配置中可修改：

| 配置项 | 说明 |
|---|---|
| `emotions` | 情绪名称与表情包目录的映射 |
| `prompt_settings.prompt_template` | 注入给 AI 的表情包使用提示词 |

`prompt_template` 中的 `{emotions}` 会被替换为当前可用情绪列表。需要写示例占位符时请使用双大括号，例如 `{{memes:高兴}}`。

---

## 数据存储

表情包存放在 AstrBot 插件数据目录：

```text
data/plugin_data/astrbot_plugin_betameme/memes/<情绪目录>/
```

支持格式：`.jpg`、`.jpeg`、`.png`、`.gif`、`.webp`。

---

## 注意事项

- 删除情绪映射不会删除图片文件。
- 默认表情包只会在首次启用时自动导入一次。
- `/betameme default delete` 只删除插件记录中导入的默认表情包，不会删除用户自行添加的图片。
- 修改配置后，可使用 `/betameme reload` 立即重新加载。

---

#### 交流群

插件反馈群：**Astrbot** (QQ群: 1080426640)
