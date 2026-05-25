---
name: visual-fallback
description: >
  当需要视觉分析但当前模型不支持视觉能力时，使用双层降级策略分析图片。
  第一层：委托 multimodal-looker 子代理；第二层：调用 MiniMax_understand_image 工具。
  触发时机：用户上传图片文件、粘贴图片、要求分析图片/OCR/图表解读等视觉任务，
  且当前模型无法原生处理图片时。必须使用此 skill 当视觉任务需要图片理解能力时。
---

# 视觉能力降级方案

## 何时使用

当用户请求涉及图片/视觉分析，但出现以下情况时：

1. 当前模型不支持视觉（看不到图片内容）
2. 任何需要图片理解但原生视觉能力不可用的场景

## 双层降级策略

### 第一层：multimodal-looker 子代理（优先）

首先尝试委托 multimodal-looker 子代理：

```
task(
  subagent_type="multimodal-looker",
  load_skills=[],
  run_in_background=false,
  description="分析用户图片",
  prompt="Analyze the image at: <图片绝对路径>\n\n<具体分析需求>"
)
```

**使用条件**：
- 图片格式：JPEG、PNG、WebP、GIF、PDF 等均可
- 图片来源：本地绝对路径或 URL

**优点**：
- 支持更多格式（包括 PDF、GIF）
- 作为子代理可进行更复杂的多轮分析

### 第二层：MiniMax_understand_image 工具（降级）

当 multimodal-looker 失败（超时、错误、不可用）时，降级到 MiniMax：

```
MiniMax_understand_image(
  prompt: "<描述你需要从图片中提取什么信息>",
  image_source: "<图片的本地绝对路径或 URL>"
)
```

**参数说明**：

- `prompt`：要分析的具体问题。写清楚你需要提取什么，例如：
  - "描述这张图片中的所有文字内容"
  - "这张图表中 X 轴和 Y 轴分别是什么？趋势如何？"
  - "OCR 识别这张截图中的所有代码"
- `image_source`：图片路径。支持：
  - 本地绝对路径：`C:\Users\liang\Downloads\chart.png`
  - HTTP/HTTPS URL：`https://example.com/image.jpg`
  - 注意：如果路径开头有 `@` 符号，需要去掉

**限制**：
- 仅支持 JPEG、PNG、WebP 格式
- 不支持 PDF、GIF、PSD、SVG

## 执行流程

```
1. 检测到视觉任务，当前模型不支持图片输入
2. 尝试第一层：multimodal-looker
   ├── 成功 → 返回结果
   └── 失败（超时/错误/不可用）→ 进入第二层
3. 尝试第二层：MiniMax_understand_image
   ├── 成功 → 返回结果
   └── 失败 → 告知用户无法分析该图片
```

## 示例

**用户**：上传了 chart.png，"分析这个图表"

**助手**：
1. 检测到需要视觉能力，当前模型不支持
2. 尝试第一层：委托 multimodal-looker
   ```
   task(subagent_type="multimodal-looker", prompt="分析 C:\Users\liang\Desktop\chart.png 的内容...")
   ```
3. 若成功，返回结果；若失败，降级到第二层
4. 尝试第二层：调用 MiniMax_understand_image
   ```
   MiniMax_understand_image(
     prompt: "描述这张图表的完整内容，包括标题、坐标轴标注、数据趋势",
     image_source: "C:\Users\liang\Desktop\chart.png"
   )
   ```
5. 将返回的文字结果呈现给用户
