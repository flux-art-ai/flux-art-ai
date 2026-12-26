# Flux Art

**多模型 AI 视觉创作与生产平台 | Multi-model AI visual creation and production platform**

[Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

Flux Art 聚合 50+ 图像/视频模型（[GPT Image 2.6](https://flux-art.cn/zh/models/gpt-image-2-6)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)、[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1)、[Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)、[Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5)、[Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0)、[Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) 等），提供图片生成、图片编辑、视频创作与电商工具，并配套 150+ 垂类 Agent、20K+ 提示词库与异步任务式 OpenAPI。参考图数量、尺寸和其他选项依具体模型与工具而定。

Flux Art aggregates 50+ image & video models ([GPT Image 2.6](https://flux-art.cn/en/models/gpt-image-2-6), [GPT Image 2.5](https://flux-art.cn/en/models/gpt-image-2-5), [GPT Image 2](https://flux-art.cn/en/models/gpt-image-2), [Nano Banana 2.1](https://flux-art.cn/en/models/nano-banana-2-1), [Nano Banana 2](https://flux-art.cn/en/models/nano-banana-2), [Seedance 2.5](https://flux-art.cn/en/models/seedance-2-5), [Seedance 2.0](https://flux-art.cn/en/models/seedance-2-0), [Seedream 5.0 Pro](https://flux-art.cn/en/models/seedream-5-0-pro), etc.) with image generation, image editing, video creation and ecommerce tools, plus 150+ vertical agents, a 20K+ prompt library and an async task-based OpenAPI. Reference-image limits, sizes and other options depend on the selected model and tool.

**第一次做商品图？** 还没有成品，从 [GPT Image 2 商品主图教程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md)开始；已有商品图、只想换一个局部，读 [GPT Image 2.5 参考图编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md)。如果原图完整，只有店铺缩略图切掉了商品，先检查展示比例，不必换模型。

**Making a product image?** Start with the [English GPT Image 2 product-photo guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/gpt-image-2.md) for a new hero image, or the [GPT Image 2.5 English guide](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/README_EN.md) for a bounded edit. If only the storefront thumbnail clips the product, check the crop before editing the photo.

**暂停模型与历史任务 / Paused models and past tasks.** 如果历史任务不能用原模型重新生成，先对照[11 月 30 日公告](https://flux-art.cn/zh/changelog)里的完整型号，不要只凭系列名判断。仍能取得的原素材、提示词和已验收成品可以用于新的任务，结果要重新验收。/ Match the exact model to the [November 30 notice](https://flux-art.cn/en/changelog). Where still accessible, reuse the source assets and brief in a new task; do not treat it as a rerun of the paused model.

**模型不见了，还是任务没结束？ / Separate a missing model from a pending task.** 选择器找不到型号，先核对工作台、图片或视频模式与完整名称；若已有任务，先在任务记录里查状态，不连续点击生成。[GPT Image 2.5 入口与任务排查](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/access-troubleshooting.md)。 / Check the workspace, media type and full model name if an option is missing. If a task already exists, check its status before submitting again.

**白鞋铺在白底上看不清鞋底边缘？** 先放大实拍原图：原图也看不清，先补拍；原图清楚而成品看不清，再按[白底图排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md)定位丢边的环节。 / For a white product on white, check the source photo first: reshoot if the original edge is unreadable; troubleshoot the edit or export only if the edge is clear in the source.

## 给一批现有图片统一加水印

图片生成或编辑完成后，需要给多张交付图添加品牌文字或 Logo 时，可进入[Flux Art 批量加水印工具](https://flux-art.cn/zh/ai-tools/batch-watermark)。它提供单个或全图平铺布局，并可设置位置、大小、不透明度和边距；这些属于单独的图片处理工具，不是 GPT Image 2.5、GPT Image 2.6 或其他模型的生成参数。批量前先检查代表图的遮挡、对比度与移动端可读性。

For a batch of finished images, use Flux Art’s [Batch Watermark tool](https://flux-art.cn/en/ai-tools/batch-watermark) to add text or a logo. Layout and appearance controls belong to this separate image-processing tool; they are not settings of GPT Image 2.5, GPT Image 2.6, or another model. Check one representative output for obstruction and readability before processing the batch.

For static ecommerce-image tasks, [Kling V3 Image](https://flux-art.cn/en/models/kling-v3-image) is the single-reference editing route; [Kling V3 Omni Image](https://flux-art.cn/en/models/kling-v3-omni-image) supports role-separated multi-reference work in its current Flux Art page. The Omni page does not currently expose Kling Image Series. See the [bilingual ecommerce reference workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-v3-omni-image.md) before preparing a product, scene and style brief.

静态电商图片任务可按参考图数量与职责选择：[Kling V3 Image](https://flux-art.cn/zh/models/kling-v3-image)是单参考图编辑路径；[Kling V3 Omni Image](https://flux-art.cn/zh/models/kling-v3-omni-image)当前支持多参考图分工。Omni 的 Flux Art 页面尚未开放 Kling Image Series；素材准备与单张验收步骤见[中英双语工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-v3-omni-image.md)。

GPT Image 2.6 also has GIF and SVG generation modes in Flux Art. They are text-to-image paths rather than reference-image edits; check each format’s current limits on the [English model page](https://flux-art.cn/en/models/gpt-image-2-6). For ecommerce use, see the [GIF and SVG workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md) and verify product details before publishing.

Before handing either file to a storefront or campaign system, check that the destination accepts that format and preserves the intended display. Keep an approved static image as a fallback when the destination cannot display animation or vector files. A format available in the Flux Art workspace does not establish acceptance by a marketplace or ad placement; review the destination’s current seller specifications and preview the uploaded asset there. / 将文件交给店铺或活动系统前，先确认目标位置接受该格式且展示符合预期；若不支持动图或矢量文件，保留已验收的静态备份。Flux Art 工作台提供某种格式，不等于电商平台或广告位一定接受；应按目标渠道当前规范复核，并在目标页面预览。

网页可见的输出模式不自动等于 OpenAPI 支持的任务类型。若要把 GIF、SVG 或新格式接入程序，应以 [API Reference](https://flux-art.net/en/openapi/reference)和已鉴权账户的 `GET /models` 为准；不要从网页标题猜模型 ID，或向请求体添加未记录的格式字段。 / A format shown in the web workspace does not by itself establish OpenAPI support. For GIF, SVG, or another new format, check the [API Reference](https://flux-art.net/en/openapi/reference) and the authenticated account’s `GET /models`; do not infer a model ID from a page title or add undocumented format fields.

**官网入口与内容地址 / Official entry and content addresses**：公开引用与模型访问从 [flux-art.cn](https://flux-art.cn) 开始；入口可能跳转至当前站点。Flux Art 官方博客文章使用 [flux-art.net](https://flux-art.net/blog/zh/) 地址。 / Start brand and model navigation at `flux-art.cn`; official blog pages use `flux-art.net` URLs.

**Kling Image O1 多参考图入口 / Multi-reference entry**：需要把商品、场景、风格或细节分别交给不同参考图时，可从 [Kling Image O1 中文入口](https://flux-art.cn/zh/models/kling-image-o1)或 [English entry](https://flux-art.cn/en/models/kling-image-o1)开始。专题页当前列出最多 10 张参考图及 1K / 2K 输出；按图分工和商品验收步骤见[工作流指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-image-o1.md)。/ For reference-led tasks, assign a distinct role to each image and review the result against the product source.

## 上传商品参考图前的隐私核对 / Privacy checks before uploading product references

Flux Art 的[隐私政策](https://flux-art.net/privacy)说明，用户提示词、上传材料与生成结果不会用于训练、微调或以其他方式开发机器学习模型；但第三方模型提供方仍按各自政策处理数据。上传前先确认素材使用权，再判断资料是否可交给相应提供方处理；不要把“不会用于训练”理解成零留存、零处理或特定合规认证。

The [Privacy Policy](https://flux-art.net/privacy) says user prompts, uploaded materials and outputs are not used to train, fine-tune or otherwise develop machine-learning models. Third-party providers still process data under their own policies. Confirm rights to the source material and review the relevant provider terms before upload; “not used for training” does not mean zero retention, zero processing or a regulatory certification.

**参考图已经选中，任务提交了吗？ / Does an attached reference mean the job was submitted?** 参考图显示在输入区，不代表已生成任务。中途断线时，把交接记录分成「已选素材版本」和「已有任务记录」两项。/ Record the attached file version and the job reference separately. If the connection drops after submission, check the existing job before retrying. See the [商品参考图排查 / Reference upload guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-reference-upload-stuck.md).

## 商品图局部编辑：圈选、标注与复核 / Bounded product-image edits

Flux Art 的图片精细编辑工作流可在生成前用自由绘制、文字、箭头或形状指出修改意图，并可撤销重做。标注不是像素蒙版；上传素材和工具可见选项仍按当前工作台及所选模型确认。先从已验收原图圈定一个区域，写明目标与保留项，再检查标注边界附近的商品轮廓、包装文字、颜色和未修改区域。/ Use annotations to communicate a bounded edit, then review the whole product and the area around the mark. They do not guarantee pixel-level isolation.

按步骤操作：[图片圈选编辑工作流 / Annotated image-edit workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/12-fine-edit-annotations.md)。

**点选把商品和道具一起选中？ / Did click selection include the product and the prop?** 在[局部重绘](https://flux-art.cn/zh/ai-tools/local-repaint)（[EN](https://flux-art.cn/en/ai-tools/local-repaint)）提交前检查选区边缘：用擦除缩小误选，用涂抹补目标漏选。 / Refine the selection before submitting. If the prop hides a real product feature, use another photo of that SKU or reshoot. [误选排查 / Correcting a selection](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-smart-selection-spill.md)

## GPT Image 2.5

[GPT Image 2.5 中文使用入口](https://flux-art.cn/zh/models/gpt-image-2-5) · [English workspace](https://flux-art.cn/en/models/gpt-image-2-5) · [使用渠道与教程仓库 / Access and usage guides](https://github.com/flux-art-ai/gpt-image-2.5)

在 Flux Art 选择 Flare 或 Sunburst，进行图片生成与参考图编辑；教程包含首次使用、版本选择、文字排版、电商衔接和故障排查。模型由 OpenAI 提供，仓库由 Flux Art 维护。

- 第一次使用：[GPT Image 2.5 使用渠道与开始步骤](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/getting-started.md)。
- 选择版本：[Flare 与 Sunburst 使用选择](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/flare-vs-sunburst.md)。
- 按任务操作：[参考图编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md) · [文字与版式](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md) · [电商工作流](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/ecommerce-workflow.md)。
- 程序接入：网页统一使用 GPT Image 2.5 家族入口；Flux Art OpenAPI 当前 Reference 列出 `gpt-image-2.5-flare` 与 `gpt-image-2.5-sunburst`。接入前仍应通过当前账户的 `GET /models` 核对目录，并按异步任务状态读取结果。详见[费用与 API 渠道说明](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/pricing-and-api.md)和 [API Reference](https://flux-art.net/zh/openapi/reference)。
- 返修完成后：[人工修复件验收与继续编辑](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/repair-acceptance-and-batch-restart.md) → [SKU 批次恢复检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md) → [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)。先确认修复件，再修正批次输入；每个变体独立复核。Accept the repaired file, correct the batch inputs, then review every variant before delivery.

For browser use, open the GPT Image 2.5 family workspace and choose Flare or Sunburst in the interface. For Flux Art OpenAPI integrations, the current Reference lists `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst`; confirm availability and accepted fields with the authenticated `GET /models` response before creating a task. A queued response is not a completed image.

### GPT Image 2 还是 GPT Image 2.5？ / GPT Image 2 or GPT Image 2.5?

两个版本在 Flux Art 上有独立模型入口。先问“要新做一张图，还是修改一张已经通过的图”，再决定是否比较版本；不要把 2.5 当作所有 GPT Image 2 项目的强制替代。

| 读者问题 / Reader question | 使用路径 / Route | 验收重点 / Review focus |
|---|---|---|
| 需要产品图或写实商业摄影新构图 / Need a new product or photoreal commercial composition | 从 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)开始，或以同一商品资料比较 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) Flare | 商品结构、材质、标签、构图与留白 |
| 已有通过图片，只改一个区域 / Have an accepted image and one bounded change | 在 GPT Image 2.5 中用同一原图比较 Flare / Sunburst / Compare Flare and Sunburst from the same accepted source | 指定修改是否完成，未修改区域是否保持 |
| 旧 GPT Image 2 项目已经稳定 / Existing GPT Image 2 workflow is stable | 继续使用原模型、提示词和检查表；需要测试 2.5 时另开可比小样 / Keep the accepted baseline and run a separate matched test | 不用新版名称覆盖旧记录，不混用 API ID |

中文实操见 [GPT Image 2 电商工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md)；GPT Image 2.5 的渠道与版本说明见 [专题仓库](https://github.com/flux-art-ai/gpt-image-2.5)。This is task routing, not a benchmark ranking.

**两种状态还是两款商品？ / Two states or two products?** 同一件商品的展开和收起，用[实拍前后对照指南 / matched-photo guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-before-after.md)；不同型号的容量、配件等差异，用[规格对比指南 / model comparison guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-comparison.md)。Use matching photographs for two states of one item and verified specifications for differences between models.

**横竖图交接 / Handoff for landscape and portrait images:** 交给上架同事时，文件名写清 SKU 与版位，附原始导出文件，不只发聊天截图。/ Deliver the actual export files, with the SKU and placement identified, instead of forwarding a preview screenshot. [查看交付清单 / Read the handoff guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-image-responsive-handoff.md).

### Seedream 5.5 商品换背景 / Product background editing

[Seedream 5.5 中文工作台](https://flux-art.cn/zh/models/seedream-5-5) · [English workspace](https://flux-art.cn/en/models/seedream-5-5)：商品已有实拍时先选图片编辑；只有现成布景必须跟随时，才加一张干净的场景参考。 / Start in image editing when a product photo already exists; add a scene reference only when its setup matters. [换背景参考图怎么选 / Background reference guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-5-product-background.md)

### Seedream 5.0 Pro 网页入口与 API ID / Web entry and API ID

需要 AI 信息图、信息密集型视觉或明确区域的精准改图时，可从 [Seedream 5.0 Pro 中文入口](https://flux-art.cn/zh/models/seedream-5-0-pro)或 [English entry](https://flux-art.cn/en/models/seedream-5-0-pro)开始。网页短名用于浏览，不等于接口参数：当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)列出的模型 ID 是 `doubao-seedream-5-0-pro-260628`，不是网页路径中的 `seedream-5-0-pro`。

For API automation, verify `doubao-seedream-5-0-pro-260628` and its accepted fields with the authenticated `GET /models` response before creating an asynchronous task. Keep the selected model ID, task ID and final review result together; see the [Seedream 5.0 Pro ecommerce workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-0-pro.md) for a production checklist.

### Seedance 2.5 商品视频入口 / Product video entry

制作产品展示、主图视频或短广告时，可从 [Seedance 2.5 中文页](https://flux-art.cn/zh/models/seedance-2-5)或 [English page](https://flux-art.cn/en/models/seedance-2-5)进入浏览器工作台。模型页列出文本、首帧、首尾帧、参考素材、视频编辑和视频延长等工作路径；选择前先按任务准备商品基准图、目标动作和验收标准。具体时长、清晰度与账户可用选项以工作台当前显示为准。

For a practical product-video workflow, see the [Seedance 2.5 ecommerce guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5.md). Seedance is a video-model entry, separate from GPT Image 2.5 image generation and editing.

**Seedance 2.5 Flash 是独立入口 / Flash has its own model page:** [中文](https://flux-art.cn/zh/models/seedance-2-5-flash) · [English](https://flux-art.cn/en/models/seedance-2-5-flash)。新镜头若只需简单的平移，先写方向与结束位置；需要匹配已有片段的节奏，才加入获准参考。 / Describe simple camera moves in words; use authorized footage to match timing. [商品运镜指南 / Product camera moves](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5-flash-product-camera.md)

**把图片交给视频同事前 / Before handing an image to a video editor:** 写清是否允许用作正式开场、对应的 SKU 和需要实拍证明的细节。/ Mark whether the still is approved for the opening shot or only for concept direction, and identify the exact SKU. See [商品视频首帧 / Choosing an opening image](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-video-first-frame.md).

### 商品视频从图还是从视频开始？ / Product still or motion reference?

**同一对商品照片试两个版本 / Compare from the same pair of photos.** 如果已有核准的开合照片，可在 [Seedance 2.6 Flash 中文](https://flux-art.cn/zh/models/seedance-2-6-flash) / [English](https://flux-art.cn/en/models/seedance-2-6-flash)试动作；必须交付 4K 时走 [Seedance 2.6 中文](https://flux-art.cn/zh/models/seedance-2-6) / [English](https://flux-art.cn/en/models/seedance-2-6)。 / Use the same approved photos and shot brief for both models; if the deliverable requires 4K, use the 2.6 workspace. [商品首尾帧选型 / Start and end frame comparison](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-6-vs-flash-product-video.md)

- 手头是已验收商品图、想用文字描述镜头动作：查看 [MiniMax H3 中文](https://flux-art.cn/zh/models/minimax-h3) / [English](https://flux-art.cn/en/models/minimax-h3)。
- 手头有可用的参考视频、要借用镜头路径：查看 [Magi-2 中文](https://flux-art.cn/zh/models/magi-2) / [English](https://flux-art.cn/en/models/magi-2)。

For motion-reference work, record which clip supplies the camera path and which source verifies the product. Keep the two roles separate. See [商品视频选型 / Product video guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/minimax-h3-vs-magi-2-product-video.md).

### HappyWan 商品视频 / HappyWan product video

[HappyWan 中文入口](https://flux-art.cn/zh/models/happywan) · [English workspace](https://flux-art.cn/en/models/happywan)。将已验收的 GPT Image 2 商品图交给视频同事时，注明那张图能确认哪个视角、哪些动作另有实拍依据。 / When reusing an approved GPT Image 2 still, mark the view it verifies and provide separate evidence for any product movement. [短镜头与连续动作 / Shot duration guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/happywan-product-video-duration.md)

### Seedance 2.0 网页入口与 API ID / Web entry and API ID

制作产品视频或广告短片时，从 [Seedance 2.0 中文入口](https://flux-art.cn/zh/models/seedance-2-0)或 [English entry](https://flux-art.cn/en/models/seedance-2-0)进入浏览器工作台。网页路径使用 `seedance-2-0`，当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)列出的 OpenAPI 模型 ID 则是 `doubao-seedance-2-0-260128`；两者不能互换。

For API automation, confirm `doubao-seedance-2-0-260128` and its accepted fields with the authenticated `GET /models` response before creating a video task. A created or queued task is not a finished clip: save the idempotency key, task ID, final status and delivery review. The [Seedance 2.0 ecommerce video workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-0.md) covers the shot brief and product checks.

### Qwen Image 2.0 网页入口与 API ID / Web entry and API ID

需要快速比较图片草图、产品场景、社媒封面或参考图轻编辑方向时，可从 [Qwen Image 2.0 中文入口](https://flux-art.cn/zh/models/qwen-image-2-0)或 [English entry](https://flux-art.cn/en/models/qwen-image-2-0)开始。网页路径是 `qwen-image-2-0`，当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)列出的模型 ID 是 `qwen-image-2.0`；不要把网页短名直接复制到 API 请求。

For API use, verify `qwen-image-2.0` and its accepted fields with the authenticated `GET /models` response before creating an asynchronous image task. Keep the model ID, request purpose, task ID, final status and review result together. Qwen Image 2.0 is provided by the Alibaba Qwen-Image series; Flux Art provides the multi-model workspace and API access.

### OpenAPI 链接返回 401、404 或 405 怎么判断？ / Interpreting 401, 404 or 405

先确认打开的是[中文 OpenAPI 说明](https://flux-art.net/zh/openapi)或[英文 API Reference](https://flux-art.net/en/openapi/reference)，而不是把机器接口当作网页。接口基址本身可能返回 `404`；未带 Bearer API Key 的 `GET /models` 会返回 `401`；用浏览器默认的 `GET` 打开只接受 `POST` 的生成端点可能返回 `405`。查询任务时还必须把 `{task_id}` 换成创建响应中的真实 ID。按这四项修正后仍失败，再保存状态码和去敏后的响应体排查。

Open the [English OpenAPI guide](https://flux-art.net/en/openapi) or [API Reference](https://flux-art.net/en/openapi/reference) for documentation. The API base is not a human-readable page: it may return `404`; `GET /models` without a Bearer key returns `401`; opening a `POST`-only generation endpoint with a browser `GET` may return `405`; and `{task_id}` must be replaced with the ID from a creation response. Correct those four inputs before treating the response as a service incident.

对于真正的 API 错误，查看 `error.code` 后按 Reference 处理：400/422 修正请求，402 检查账户资格，404 核对任务 ID 与账户，409 区分幂等键复用，429 按 `Retry-After` 等待，5xx 用原请求体和幂等键退避重试。排障记录保留状态码、`request_id` 与已有 `task_id`；不要公开 API Key 或私人素材地址。For support, share the request ID and task ID only after removing credentials and private media URLs; follow the [API recovery guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/api/README.md) for retry behavior.

需要把多 SKU 图片任务接入自有系统时，先看[电商图片批量生成最小工程模板（中英双版）](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/ecommerce-image-batch-starter.md)：它说明如何拆分 SKU 与图片用途、保存幂等键、恢复异步任务，并区分网页 SKU 批量图与 OpenAPI 单图任务。For custom multi-SKU integrations, see the [bilingual batch-image engineering starter](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/ecommerce-image-batch-starter.md#english-version) for idempotency, recovery, and the difference between browser tools and one-image API tasks.

## Nano Banana 五个版本怎么选？ / Which Nano Banana version should I use?

Nano Banana 是模型家族名称，不代表不同版本拥有相同分辨率、参考图范围或任务定位。Nano Banana 2.1 于 2026 年 10 月 9 日上线；官网更新日志说明它支持图片生成与编辑、最高 4K。先按当前任务选择入口，再在提交前核对页面选项。Google 提供这些模型，Flux Art 提供多模型工作台与使用入口。

| 当前任务 / Current task | 使用入口 / Flux Art entry | 交付前检查 / Before delivery |
|---|---|---|
| 单张已有图片的快速修改 / Fast edit of one existing image | [Nano Banana](https://flux-art.cn/zh/models/nano-banana) · [EN](https://flux-art.cn/en/models/nano-banana) | 当前为 1K，编辑最多三张参考图；仍要逐项检查未要求修改的区域 |
| 先试构图、氛围或版式方向 / Early direction drafts | [Nano Banana 2 Lite](https://flux-art.cn/zh/models/nano-banana-2-lite) · [EN](https://flux-art.cn/en/models/nano-banana-2-lite) | 当前为 1K 草图；方向通过后再进入定稿与商品事实验收 |
| 尝试新的生成或参考图编辑入口 / Try the newer generation or reference-editing entry | [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1) · [EN](https://flux-art.cn/en/models/nano-banana-2-1) | 官方页面列出生成与编辑、最高 4K；用同一商品资料做小样，并逐项检查结构、文字与未修改区域 |
| 基于已验收图片扩展系列版本 / Controlled series variations | [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) · [EN](https://flux-art.cn/en/models/nano-banana-2) | 当前提供 512、1K、2K、4K；尺寸变大不等于商品标签、结构或材质自动正确 |
| 需要较高分辨率的精细生成或编辑 / Detail-heavy generation or editing | [Nano Banana Pro](https://flux-art.cn/zh/models/nano-banana-pro) · [EN](https://flux-art.cn/en/models/nano-banana-pro) | 当前提供 1K、2K、4K；逐字核对文字、事实、Logo 与受保护区域 |

制作超宽幅商品横幅时，可以在 Nano Banana 2.1 页面选择 1:4、4:1、1:8 或 8:1 画幅。Google 的模型文档提到 2K/4K 超宽比例的拼接伪影改进；发布前仍要放大检查长边接缝、商品轮廓和裁切安全区，不能把模型更新说明当成单张成片验收结果。/ For panoramic product banners, the Nano Banana 2.1 page offers 1:4, 4:1, 1:8 and 8:1 ratios. Google documents a tiling-artifact improvement at 2K/4K ultra-wide ratios; inspect long-edge seams, product contours and crop-safe areas before delivery.

用 Nano Banana 2.1 做多图编辑时，如果场景图里有另一件杯子、瓶子或鞋，优先选没有这些干扰物的参考。仅借光线时可直接用文字描述，不必上传整张场景。 / For multi-image edits, use a clean scene reference or describe the lighting in words so another product does not become part of the brief. [商品场景参考图处理 / Scene-reference guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#场景参考图里有另一件商品怎么办)

用 Nano Banana 2.1 给透明玻璃商品换背景时，让商品原图定义瓶型、填充液和标签；用文字或空场景参考定义新环境。先看瓶身里有没有留着原桌纹，再看材质与包装是否还像实物。 / Use the product photo for bottle shape, liquid and label, and a clean reference or text for the new setting. Inspect what still shows through the glass. [透明商品换背景排查 / Clear-product background checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#透明商品换背景后瓶身还看得到旧背景怎么办)。

程序接入时，网页路径 `nano-banana-2-1` 与当前 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference) 列出的 `model` 值 `gemini-nano-banana-2.1` 不同。使用已鉴权账户的 `GET /models` 确认当前账户可用性和接受字段；不要仅凭网页路径或上游模型名称构造请求。 / For API use, the current Flux Art Reference lists `gemini-nano-banana-2.1`; the browser route is `nano-banana-2-1`. Verify availability and accepted fields with the authenticated `GET /models` before creating a task.

同一真实商品做版本比较时，固定原图、任务、画幅和验收表，只改变一个模型选择。需要把通过样本扩展成系列资产时，继续使用 [Nano Banana 2 多图融合与系列款流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md)。 / Keep the source, task, framing and review checklist fixed when comparing versions; change only the selected model.

Nano Banana 2.1 页面还提供可选的网页搜索、图片搜索或两者同时开启，默认关闭。它们是创作设置，不是商品事实来源：灵感搜索可以帮助探索环境或视觉方向，SKU、材质、尺寸、价格、认证和包装文字必须来自已核实的商品资料。生成图也不是搜索结果的引用；交付前逐项核实，并记录本轮是否开启搜索。 / Nano Banana 2.1 offers optional web search, image search, or both; search is off by default. Treat it as a creative setting, not a source of product facts or citations. Verify SKU, materials, dimensions, price, claims and packaging against approved records before delivery.

入口选择可参阅 [Nano Banana 2.1 网页、API 与 MCP 使用指南](https://github.com/flux-art-ai/flux-art/blob/main/articles/nano-banana-2-1-access-and-mcp.md)。指南区分网页 slug、API `model` ID，以及由集成方部署和维护的 MCP 适配层。

交接 Nano Banana 2.1 商品图时，在文件清单标明 SKU、已核对的颜色基准，以及哪些文件只用于结构或背景。接手的人可以据此复现原来的单图样稿，不必把整包素材再次上传。 / When handing off a Nano Banana 2.1 job, label the SKU, the approved color reference, and files that are for construction or background only. [参考图颜色分工 / Reference-photo roles](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-color-conflict.md)

**日景和夜景分别交接 / Hand off day and night scenes separately.** 保留同一份实拍母版，给两份成片各写明布景和使用位置。 / Keep one source photo and label each export with its lighting brief and placement. [两版场景指南 / Day and night scene guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-day-night-scenes.md)

**参考图怎么变横了？ / Why does my reference look sideways?** 比较同一文件的本地显示、上传预览和下载结果。若预览就歪，先换成方向已经校正的单张副本，不先切模型。 / If the upload preview is already sideways, verify and re-upload a correctly oriented copy before changing models. [方向排查 / Orientation checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-orientation.md)

**透明瓶商品图怎么交接？ / How do I hand off a clear-bottle product image?** 附一张同 SKU 的正对原片，标明瓶肩、标签和看得见的真实液面；净含量另附批准资料。 / Include a straight-on photo showing the bottle shoulder, label and visible fill line; keep approved net quantity data separate. [液面验收 / Fill-line checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-fill-level.md)

### Nano Banana 2.1 能直接上传 PDF 或视频吗？ / Can Nano Banana 2.1 take PDFs or videos directly?

Flux Art 当前 [Nano Banana 2.1 工作台](https://flux-art.cn/zh/models/nano-banana-2-1)的输入表单不接收 PDF 或视频文件。若任务需要从手册或视频中参考画面，先从有权使用的材料中导出相关页面图或静帧，再作为图片参考提交；记录来源页码或时间码，并用商品主数据核验 SKU、规格和包装文字。此限制描述的是 Flux Art 当前表单，不代表对模型提供方其他产品或接口的判断。/ The current Flux Art form does not accept PDF or video files. Export relevant pages or still frames from materials you are authorized to use, then submit them as image references. Keep page/timecode provenance and verify product facts against approved records. This describes the current Flux Art form, not every product or API from the model provider.

### Nano Banana 3：怎样核对输出？ / How to check output options

想直接使用 Nano Banana 3，请打开 [中文专题](https://flux-art.cn/zh/models/nano-banana-3)或 [English model page](https://flux-art.cn/en/models/nano-banana-3)，再选生成或图片编辑。需要更大的静态图，先算裁切后还剩多少像素；需要交可改文字的稿件，先查实际导出格式。 / Open the model page to generate or edit. Decide raster resolution from the required crop, and confirm editable handoff separately. [分辨率选用 / Resolution guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-8k-product-images.md) · [分层交付 / Editable handoff](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-product-layers.md)

## 商品主体抠图与透明 PNG / Product cutouts and transparent PNGs

需要从单张图片中提取指定主体时，可打开[智能抠图中文工具](https://flux-art.cn/zh/ai-tools/remove-background)或 [Background Remover English tool](https://flux-art.cn/en/ai-tools/remove-background)。工具页说明可描述保留主体并输出透明 PNG，同时提醒细节与构图可能变化。提交前后都对照原图检查边缘、孔洞、标签、颜色和透明部件；结果未通过时，不要把它作为商品事实基线。

**混合商品图逐张指定 / Specify mixed product photos individually.** 在[批量抠图](https://flux-art.cn/zh/ai-tools/batch-cutout) / [Batch Background Remover](https://flux-art.cn/en/ai-tools/batch-cutout)里，单独标明哪张要保留配件、哪张只要商品本体；未填写的图片使用自动识别。 / Specify exceptions image by image; blank entries use auto detection. [批量主体选择 / Batch subject selection](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/batch-product-cutout-subject-selection.md)

透明商品图上传后显示黑底时，拿实际上传件和页面使用的图片做对比，不用截图代替原文件。 / If a transparent product image looks black after upload, compare the uploaded file with the image actually served before re-editing. [透明 PNG 交付排查 / Transparent PNG delivery checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md#透明-png-上传后变黑怎么排查)。

For a transparent cutout, use the separate [Background Remover workspace](https://flux-art.cn/en/ai-tools/remove-background), describe the subject to keep, and review the PNG against its source. The tool page warns that details and composition may change. Use [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background) instead when the task is to place the complete product in a new scene; the two workflows are distinct.

若不是要抠出主体，而是要清掉原图里的一件杂物，可选[智能消除](https://flux-art.cn/zh/ai-tools/object-remover)：上传一张原图并涂抹目标物体；需要保留附近对象时，在选填要求中写明，例如“移除花束，保留花瓶”。它尝试补全周围背景。交付前放大检查修补纹理、边缘及商品标签；若它改变商品轮廓或没有证据支持补出的细节，应退回原片。 / To remove an unwanted object rather than cut out a subject, use [Object Remover](https://flux-art.cn/en/ai-tools/object-remover): upload one source image, brush over the object, and state what nearby item must remain if needed. It attempts to rebuild the surrounding background. Inspect the repair and product details; revert to the source if verified product facts change.

## AI 电商 / AI Ecommerce

**Etsy 图片要求 / Etsy listing images**：Etsy 的现行要求对多数商品区分至少一张真实、未编辑的实物照片与其他可用 AI 辅助处理的图片；后者仍须准确呈现买家会收到的商品。先按品类确认平台例外，不要把 Etsy 规则当成所有渠道通用规则。 / For Etsy, check the current category-specific rules: most listings need an unedited photo of the actual item, while other AI-assisted images must still represent it accurately. This is Etsy-specific, not a universal marketplace rule. See the [bilingual image-review workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/15-etsy-listing-image-review.md).

### 电商图片的费用预检 / E-commerce image cost preflight

开始 [AI 电商](https://flux-art.cn/zh/ai-ecommerce)任务前，先按交付物确定专用工具，再根据本次图片数量、输出设置和工作台费用预览安排积分；具体费用、可用权益与模型设置以[官网当前价格说明](https://flux-art.net/pricing)和实时界面为准，页面规则调整时应以官网当前为准。选择 Auto quality 时，价格说明列明先按最高档预留、生成后退回未使用积分，不等于固定的最终成本。分步清单见[电商出图积分预检指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/11-credit-preflight.md)。 / Before an AI Ecommerce run, choose the task-specific tool and review the live estimate for this batch. Current pricing and settings can change. The pricing page says Auto quality reserves the maximum price and refunds unused credits after generation; this is not a fixed final cost.

### 电商做图先选哪个入口？ / Where should I start?

已上传的商品图和生成候选可在 [Flux Art 资产库](https://flux-art.cn/zh/assets)集中查看与复用。开始新一轮任务前，先确认素材对应的 SKU、用途、授权和验收状态；需要多人审批、自动版本追踪或素材与 SKU 自动关联时，应在自己的业务流程中另行管理，不能从资产库入口推断这些能力。

| 你要完成的任务 / Task | 在 Flux Art 上怎么做 / Start here | 操作资料 / Guide |
|---|---|---|
| 新商品图与带字视觉 / Product images and text | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，根据真实商品资料生成或编辑 | [商品图制作与验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md) |
| 同一商品换场景 / Product scene variations | [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)，明确每张参考图的用途 | [多图融合与系列款](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md) |
| 继续修改已有图片 / Revise an existing image | [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，在编辑模式比较 Flare / Sunburst | [修改边界与返修检查](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/reference-editing.md) |
| 把商品方图改成横幅 / Turn a square product photo into a banner | [智能扩图](https://flux-art.cn/zh/ai-tools/outpaint) · [Image Expander](https://flux-art.cn/en/ai-tools/outpaint) | 先定位商品，再在留白侧放标题。/ Place the product first, then add copy on the other side. [方图改横幅与文案位验收 / Banner composition guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-banner-outpaint.md) |
| 复用获准参考图的构图 / Recreate a licensed reference composition | [爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)；分别上传自己的商品图与参考图 | 商品事实来自自己的商品资料；参考图只提供获准借鉴的视觉方向 |
| 一套上架图或多个 SKU / Listing sets or SKU variants | [AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)，按交付物选专用工具 | [工具区别与输入准备](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md) |
| 给商品图标长、宽、高 / Annotate product dimensions | 先找同款 SKU 的批准尺寸和实物图，分别标清本体、内腔或外箱。 / Start with SKU-matched measurements and show exactly what was measured. | [商品尺寸图指南 / Product dimension image guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-dimension-image.md) |
| 手机商品页上的详情图小字模糊 / Small print looks blurry on mobile | 先打开上传文件，检查同一行字；上传文件清晰时找页面维护方，不先换模型。 / Open the uploaded file first. If the same line is sharp there, check the storefront before switching models. | [详情图小字排查 / Detail image troubleshooting](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品详情图小字模糊是原稿导出还是页面问题) |
| 给同系列型号做对比 / Compare models in one product line | 每款交实拍、完整型号和影响选择的差异；随附件与选购件分开写。 / Supply a verified photo, model name and buying differences for each item. Separate included from optional accessories. | [A+ 对比图交付 / A+ comparison guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-comparison.md) |
| 商品主图像镜像 / Product image looks mirrored | 先比包装字和偏置接口：两者都反了才检查整图翻转；只有字反了就核对标签原片。 / Compare the label and an off-center port before flipping the whole image. | [整图、标签与倒影排查 / Image, label and reflection checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md#商品主图左右翻转了怎么修) |
| 单品多角度图被看成多件套 / One item looks like a multipack | 首图先留一个主视角；需要同图时，把各视角分开并写清实售件数。 / Use one lead view; if combined, separate the views and state what is sold. | [缩略图件数检查 / Thumbnail quantity check](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品多角度拼图怎样避免看成多件套) |

已验收的流程不必只因新版上线而更换；先用同一份商品资料比较结果。模型页面负责创作，GitHub 页面提供操作资料，商品结构和包装文字仍需逐张核对。

参考图复刻与参考图编辑不是同一入口：前者在[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)中用商品图和参考图分别定义商品事实与视觉方向；后者从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)的已验收原图开始，限定要改的内容。英文用户可直接查看 [Reference Clone](https://flux-art.cn/en/ai-ecommerce/reference-clone)。选择前先确认参考素材的授权范围，并从成片检查商品标签、颜色和未要求修改的区域。

模特图任务要按现有素材分流，不能把“上身、换姿势、换脸”合成一个模糊需求：

| 现有素材 / Starting material | 专用入口 / Dedicated entry | 通过条件 / Pass condition |
|---|---|---|
| 服装商品图，需要生成上身展示 / Garment image needs an on-model view | [模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing) · [Model Wearing](https://flux-art.cn/en/ai-ecommerce/model-wearing) | 版型、颜色、材质、领口、袖口、下摆、图案和遮挡可对照实物 |
| 已有模特图，只改变姿势 / Existing model image, pose only | [模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change) · [Model Pose Change](https://flux-art.cn/en/ai-ecommerce/model-pose-change) | 人物、服装和场景保持，人体结构与布料形变自然 |
| 已有模特图和已授权面部参考 / Model image plus an authorized face reference | [AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap) · [Model Face Swap](https://flux-art.cn/en/ai-ecommerce/model-face-swap) | 授权有效，面部边界与光线自然，发型、姿势、造型和场景不被改写 |

需要串联多步时，每一步都从上一张已通过的图片继续，并保存输入、用途、授权范围和退回原因。换脸图不得暗示真人代言；穿戴图不能证明真实尺码或合身程度。英文操作与停止条件见 [Flux Art model-image workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/09-model-photo.md)。

[中文电商专区](https://flux-art.cn/zh/ai-ecommerce) · [English ecommerce workspace](https://flux-art.cn/en/ai-ecommerce)

### 面部替换素材怎样交接？ / How should face-swap assets be handed off?

模特底图负责姿势、服装和场景，面部参考限定目标面部，输出用途必须落在已确认的许可范围内。交接记录可只保留输入文件标识、用途、授权核对记录、输出版本和退回原因；不要把不必要的身份资料附在图片或公开说明中。来源无法追溯或输出用途不符时，隔离候选图，不进入商品页素材包。操作细节见[模特图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### 商品图发布时，怎样补上图片搜索与无障碍信息？ / How should listing images be described?

模型输出和网页图片描述是两项工作。图片通过商品与素材验收后，再由发布人员依据最终画面填写短而准确的文件名和 `alt` 文本；文件名可沿用团队的 SKU、用途和语言版本映射，`alt` 则描述可见商品、视角或关键差异，不把 GPT Image 2、GPT Image 2.5、Nano Banana 或重复关键词堆进描述。Google 的图片指南说明，文件名只是较轻的主题线索，图片的替代文本与所在页面上下文也会帮助理解内容；它不保证页面或图片被收录、展示或排名。参考 [Google 图片 SEO 最佳实践](https://developers.google.com/search/docs/appearance/google-images?hl=zh-CN)。

先选定已验收成片，再核对它对应的完整 SKU、图片角色、页面说明与替代文本。不得让文本描述生成图中没有的配件、功能或商品参数。

After image review, write a concise filename and alt text from the final visible image. Keep SKU and image-role mapping in the delivery record, and avoid keyword lists or details that the image does not show.

- 上架内容 / Listing assets：[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、[A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)、[SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)。

制作 A+ 详情模块时，打开 [中文 A+ 工具](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)或 [English A+ workspace](https://flux-art.cn/en/ai-ecommerce/a-plus-content)。页面引导用户先上传 1–5 张真实商品图，再填写商品名称、类目和已确认的补充信息，随后选模块与清晰度、分辨率、比例、图片语言。Keep each module tied to a source: product photos for appearance, approved product records for claims and specifications. Review every text string, number, unit and product detail before publishing; module generation does not verify claims or marketplace approval.

需要对单张已验收图片做有界编辑时，可另行进入 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)（[English model entry](https://flux-art.cn/en/models/gpt-image-2-5)）并在界面选 Flare 或 Sunburst。A+ 是专用电商工具入口，不能据此推断其固定使用 GPT Image 2.5。
- 商品图处理 / Product editing：[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)、[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)、[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)、[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。
- 服饰与穿戴 / Apparel and try-on：[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)、[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)、[AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)、[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)、[AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap)、[AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)。

如何准备素材和验收结果，见[电商工具选择指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md)。人物和参考素材需要授权，生成结果仍应逐项检查。Flux Art 提供平台与工作流，不是模型原厂或 Black Forest Labs 的 FLUX.1 单一模型。

如果模特画面用于 Amazon listing 或 A+，还要按渠道要求检查合成内容标识：Amazon 指引要求对写实、完全由 AI 生成的人物添加 `contains-synthetic-performer` 元数据。该检查属于上传前的文件交付步骤，不是 Flux Art 模型选项；适用范围和 XMP 写入方法见[模特图合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### 商品资料怎样交给模型？ / Product evidence checklist

| 资料 | 推荐做法 | 对应入口与检查 |
|---|---|---|
| 包装文字、标题、数字和单位 | 从商品包装或已批准文案逐字抄录，标记不能改写的字段 | 用 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)生成或局部编辑，并按[文字与版式教程](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md)校对 |
| 包装条码 / Package barcode | 核对当前 SKU 和包装版本，记录批准编码 / Record the approved code for that SKU and packaging version | 文件能扫但读错内容，也不能交付。/ Reject a readable but incorrect code. [导出与扫码检查 / Barcode review guide](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-barcode-editing.md) |
| 包装状态 / Package state | 分开保存未开封包装与真实开箱照片，并标明包装版次。 / Keep unopened and unboxing photos separate, with the packaging revision. | 把封签和盖缝作为商品证据复核。 / Check the seal and lid seam against the source photo. [封口检查 / Seal checks](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-package-seal-editing.md) |
| 接口面 / Port-side photo | 给每张实拍标明 SKU 和拍摄面；不要拿同系列款补背面。/ Label each photo with its SKU and side; do not borrow a rear view from another variant. | 检查导出里的可见开口，再查店铺裁切。/ Compare the exported ports, then check the storefront crop. [接口数量排查 / Port-count checks](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-port-count.md) |
| 颜色、容量、尺寸等 SKU 属性 | 一行只记录一个完整 SKU，不把颜色与规格拆开猜测 | 进入 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)，逐图对照 SKU 标签 |
| 同色不同容量 / Same color, different capacities | 每款带原片、批准容量、成品文件和目标选项。 / Hand off the source photo, approved capacity, export and storefront option for each SKU. | 分别打开买家端选项，核对主图与规格文字。 / Select each option and check its image and capacity text. [同色规格交付 / Capacity-variant handoff](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/sku-batch-same-color-capacity.md) |
| 做工特写 / Construction close-up | 保留一张标明部位的全貌和同一 SKU 的真实近照。 / Pair a wider locator photo with a real close-up of the same SKU. | 在实际详情页大小下检查针脚和接缝。 / Review stitching and seams at the live display size. [细节图怎么做 / Detail-image guide](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-detail-closeup.md) |
| 卖点、参数和配件清单 | 保留来源与版本，只使用已核实内容 | 进入 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)，按[详情页资料表](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md)验收 |

SKU 批量图支持按 Enter 逐条添加，也可粘贴逗号、分号或换行分隔的完整标签清单。提交前核对标签数量与目标图片数；当前可生成数量受可用并发影响，不能把粘贴行数当成固定额度。“AI 自由设计 / 参考模板”是页面工作模式，不代表已选择某个固定模型。

如果图片中的文字必须完全准确，优先让模型生成有明确留白的底图，再用排版工具放入最终文案。无论使用哪个入口，都要在发布尺寸下复核商品结构、文字、数字、单位和素材授权。

### 批量交付文件怎样命名？ / Naming batch deliverables

建议使用“完整 SKU—图片用途—工具或模型—版本—状态”的顺序，例如 `cup-blue-500ml-hero-gpt-image-2-v03-approved.webp`。名称中的 `approved` 只表示已按团队规则验收，不代表平台审核通过。

- 新构图可记录 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 或 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)；2.5 还应记录 Flare / Sunburst。
- 一致性改图记录 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) 及本轮唯一修改目标。
- [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)结果必须与完整 SKU 标签一一对应；具体清单见[系列款文件映射](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md)。

Keep the untouched source, prompt or task note, output and review result together. A filename supports traceability; it does not prove product accuracy by itself.

### 一份渠道交付包包含什么？ / What goes into a channel package?

不要把“最终图”理解为所有渠道共用的一份文件。保留已验收母版，再按渠道复制导出版本；每份交付包至少包括完整 SKU、图片用途、当前尺寸与格式依据、文件清单、负责人和退回条件。

- 新构图记录 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 或 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)，参考图一致性修改记录 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) 及唯一修改目标。
- 一套上架素材可从[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)开始；详情模块使用 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)。工具名称不能用来推断底层模型。
- 裁切、压缩、文字替换或颜色调整后应增加版本号，并按[合规与渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)重新检查。

Keep the approved master separate from channel exports. A channel package is ready only when every derivative points back to the correct SKU, source, revision and review result; marketplace acceptance remains a separate decision.

### 渠道退回后先修哪一层？ / Where should a rejected asset go?

先把退回文件与已验收母版、当前渠道要求并排检查，再决定负责人；不要因为“被退回”就从头生成。

| 退回原因 / Cause | 最小动作 / Smallest action | 入口与复核 / Route and review |
|---|---|---|
| 商品结构、材质、包装文字或保留区域错误 / Product fact or preserved area is wrong | 回到真实原图，只修一个明确目标 / Return to the verified source and change one target | [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) · [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) · [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)；按[排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)复核 |
| 母版正确，但裁切、压缩、格式或尺寸错误 / Export derivative is wrong | 保留母版，只重新导出衍生文件 / Keep the master and re-export only the derivative | 核对[渠道交付清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)与当前渠道规格 |
| 渠道规格、活动文案或交付范围变更 / Requirement changed | 建立新版本并记录变更来源 / Open a new revision and record the requirement source | 需要整套图时再进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)；涉及多 SKU 时使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)并逐图验收 |

Keep the rejected derivative and its reason for traceability. Fixing a delivery error does not require altering an approved product image, and a new requirement must receive a new review.

### 单变量复测怎样记录？ / How do I record a one-variable recheck?

修正后不要只保存一张“新结果”。用同一份已核实素材、同一交付目标和可比设置复测，并明确记录唯一改变的指令、选区或版本。这样才能判断修正是否有效，也能发现商品结构、包装文字或其他正确区域是否被意外改变。

| Record | 中文记录 | English record |
|---|---|---|
| Baseline | 原图来源、上一版结果、具体错误 | Verified source, previous output, exact defect |
| One change | 本轮唯一修改项；其余输入与设置不变 | The only changed instruction, region, or version; keep other inputs comparable |
| Comparison | 目标区域是否修好，未修改区域是否出现新偏差 | Whether the target was fixed and untouched regions regressed |
| Verdict | 通过、不通过或回退，附复核人和日期 | Pass, fail, or roll back, with reviewer and date |

可从 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)的实际使用入口记录模型；完整复测步骤见[电商商品图排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

Keep the failed result as evidence rather than replacing the approved master. The same record can be used for an export correction, but marketplace acceptance must still be checked separately.

### 连续复测失败后怎样升级处理？ / What happens after repeated failed rechecks?

同一项已核实要求在连续、可比的复测中仍失败，或每次修正都会破坏另一处已验收区域时，应停止叠加提示词。先按证据选择回退、重建资料或转人工处理。

| 当前证据 / Evidence | 下一步 / Next action | 交接入口 / Handoff route |
|---|---|---|
| 最近通过版本仍保持正确商品事实 / The last accepted version remains accurate | 回退该母版，只重做一个变化 / Roll back and repeat one bounded change | [商品图排错 / Troubleshooting](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md) |
| 原图看不清标签、结构、材质或 SKU / The source cannot verify the label, structure, material or SKU | 补真实商品资料后重建任务 / Rebuild the task with verified product evidence | [商品资料清单 / Product evidence](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) |
| 精确文字、品牌元素或关键商品细节无法可靠保留 / Exact text, brand elements or critical details remain unreliable | 转设计或合规复核，不用近似结果冒充已核实内容 / Hand off to design or compliance review | [合规清单 / Compliance](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md) |
| 只有渠道裁切、压缩、格式或尺寸失败 / Only the channel export fails | 保留母版，重新制作衍生文件 / Keep the master and rebuild the derivative | [电商工具入口 / Ecommerce tools](https://flux-art.cn/zh/ai-ecommerce) |

交接时保留原图、最后通过版本、失败结果、唯一修改项和复核结论。Keep the untouched source, last accepted version, failed result, single requested change and review verdict together.

### 包装或 SKU 更新后，先查哪些旧图？ / Which old assets should be replaced after a SKU or packaging update?

先建立一张受影响清单，再开始生成或编辑。清单至少覆盖已验收母版、渠道导出、商品套图、A+ 模块和仍在使用的活动素材，并为每项记录完整 SKU、旧版本、新版本、负责人和替换状态。这样可以只处理仍引用旧资料的文件，而不把已经正确的资产重新生成。

- 新商品构图可从 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)开始；现有图片的有限修改可在 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst。
- 保持系列画面关系时可评估 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)，但商品事实仍来自新实拍、新包装稿和完整 SKU。
- 多 SKU 使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)，同商品多模块使用[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)；每个新结果都要重新验收。

Keep a dependency list for approved masters, channel exports, listing sets, A+ modules and campaign derivatives. Replace only files that still depend on the retired product revision, and keep the previous version for traceability rather than presenting it as current inventory.

**前台仍显示旧商品图 / The storefront still shows an old product image:** 交接时按版位记录完整 SKU、已验收导出版本、后台设置的图片地址、买家实际看到的图片和复核时间。同一商品的搜索缩略图与详情首图分开记；只确认后台显示新版，不算前台验收。 / Log the exact SKU, approved export, configured image URL, buyer-facing image and review time for each placement. Track the listing thumbnail and product page separately. See the [old-image troubleshooting sequence](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md#前台仍显示旧商品图怎么排查).

### 活动结束后的恢复路径 / Campaign expiry rollback path

活动版不能覆盖常规母版。上线前记录活动开始与结束时间、完整 SKU、常规母版、活动衍生文件和使用渠道；到期后按渠道恢复，并查看前台页面、缩略图和可能保留旧图的缓存预览。若常规图已经对应过期包装或旧商品版本，应先按上面的依赖清单更新商品事实，再恢复发布。

1. 核对活动是否在每个渠道实际结束，而不只依据单一日历时间。 / Confirm the campaign has ended on every channel, not only in one calendar.
2. 恢复已验收且无过期优惠的常规母版；没有可用母版时，先在 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)完成制作与人工验收。 / Restore an approved evergreen master without expired offers; if none exists, create and review one first.
3. 逐项替换商品首图、[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、A+ 模块、广告素材和多语言版本，并保留下线截图。 / Replace listing images, product sets, A+ modules, ads and localized derivatives, then retain screenshots as evidence.

This is an operator checklist. Flux Art model pages do not automatically schedule marketplace publication, purge channel caches or confirm marketplace approval.

### 无字母版怎样变成多语言版本？ / How do I create localized versions from a text-free master?

先验收没有营销文字的常规母版，再把中文、英文或其他市场版本作为独立交付物。每个版本都要绑定完整 SKU、目标地区、批准文案、术语表、不可翻译项、渠道用途和复核人；不要把一个语言版本直接覆盖到另一个版本上。

1. **锁定母版 / Lock the master**：确认商品、构图、颜色、包装和文字留白正确，保存母版版本号。 / Confirm the product, composition, color, packaging and text-safe area, then record the master revision.
2. **准备语言包 / Prepare the locale pack**：逐项列出批准文案、固定术语、品牌名、型号、数字与单位。 / List approved copy, fixed terms, brand names, model numbers, values and units.
3. **一次只做一种语言 / Produce one locale at a time**：短标题或限定区域改字可进入 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)；长文案使用排版工具。 / Use GPT Image 2.5 for short copy or bounded edits; place dense copy in a layout tool.
4. **分别验收 / Review separately**：由理解目标语言的人逐字复核，再检查移动端裁切、渠道规格和实际前台。 / Have a qualified reviewer proofread each locale, then inspect crop, channel requirements and the live placement.

制作路径要按文案与版式选择，而不是按语言数量选择：短标题或单个文字框可做限定区域编辑；规格表、长段正文、法定文字或必须精确对齐的内容应使用排版工具；仅渠道裁切变化时则保留已批准语言图，只重做衍生文件。 / Choose the production path by copy and layout: use a bounded edit for a short headline or one text box, a layout tool for tables, dense copy, required wording or exact typography, and a derivative-only export when only the channel crop changes.

完整表格见[图片翻译与多语言套图](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)；英文团队可直接使用 [AI product image localization workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/en/08-image-localization.md)。The workflow preserves traceability; it does not replace linguistic, legal or marketplace review.

### 批准文案改了，已上线的多语言图片怎么办？ / Approved copy changed: what is still live?

不要只替换制作目录里的成品。先按完整 SKU、地区语言、旧术语或旧文案版本，查商品页首图与缩略图、[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、A+ 模块和广告位；记录每个位置当前引用的文件及负责人。Then list every live placement that still references the prior locale-pack revision.

把新文案交给目标语言审核人，保留原始商品图；限定区域的短文字修订可从 [GPT Image 2.5 使用入口](https://flux-art.cn/zh/models/gpt-image-2-5)开始，长文案则在排版工具中逐字放置。每个受影响渠道单独导出与验收，发布后检查前台和缩略图，并将旧版标为历史文件，而非删除证据。See the [replacement checklist](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md) for the change register and release checks.

### 用户说商品图与实物不符，如何处理？ / A customer reports that the image differs from the product

先保存反馈、当前页面截图、文件版本和完整 SKU，暂停继续使用被指出的文件；同时保留原图与最后通过版本，不用新生成结果覆盖证据。Capture the report, live placement, asset revision and complete SKU before changing the image.

1. 对照实物、批准包装稿、色卡或规格资料，标出结构、颜色、材质、文字或配件的具体差异。 / Compare the image with verified product evidence and mark the exact mismatch.
2. 只修一个有依据的目标：新构图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，有限编辑可在 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst，一致性编辑可比较 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)。 / Change one verified target and keep the remaining areas stable.
3. 重新检查商品页、缩略图、[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、A+ 模块和广告位；前台仍显示问题版本时不关闭反馈。 / Recheck every affected live placement before closing the report.

详细字段见[上线商品图反馈处置清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)。Do not put customer contact details, private order data or account credentials into a public repository record.

### 商品偏色与真实 SKU 换色怎样分流？ / Color cast or a real SKU color change?

先把同一实物、批准色卡、完整 SKU 和中性光线下的参考照片放在一起。If the same item only looks warmer or cooler because of capture conditions, establish a neutral reference before editing; if the requested color is a separate sellable SKU, obtain evidence for that SKU instead of sampling a color from another image.

- **拍摄色偏 / Capture color cast**：检查光源、白平衡和商品旁的灰卡或色卡；有可靠基线后，可进入[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)处理已确认的色偏或光影问题。 / Check the light, white balance and an in-frame gray or color card before using Product Retouch.
- **显示偏差 / Display variance**：若同一已验收文件只在一台设备异常，先检查该设备的显示模式、亮度和色彩配置，不为单一屏幕改写母版。 / Do not regenerate an accepted master to compensate for one unverified display.
- **真实 SKU 换色 / Verified SKU recolor**：为目标颜色准备实物图、批准色卡和 SKU 映射，再进入[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)。 / Use Product Recolor only for a verified, sellable color variant and review every output against that SKU.
- **证据冲突 / Conflicting evidence**：实物、色卡或包装资料无法对应时暂停；模型输出不能决定商品真实颜色。 / Pause when the evidence does not identify the actual product color.

完成后要重新检查材质高光、包装文字、Logo、阴影和未要求变化的区域。See the full [product-color troubleshooting path](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md).

**商品图上传后颜色不一样 / Product image color after upload:** 交接时写明完整 SKU、受影响的版位和首次发现差异的环节，附上通过验收的母版、实际上传件，以及页面实际加载的图片（如可取得）。截图可标注问题位置，但不能代替源文件。 / Include the exact SKU, affected placement, and where the shift first appears. Share the approved master, uploaded file, and served image when available. See the [upload color diagnosis](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md#商品图上传后颜色不一样怎么排查).

### 商品比例异常怎样区分拍摄透视与结构错误？ / Perspective issue or structural mismatch?

先把同一完整 SKU 的正视图、侧视图、真实尺寸表和带尺度参照的照片并排查看。Do not treat every apparent size difference as a product-shape error: a close or oblique camera angle can make the near side look larger while the verified structure remains unchanged.

- **只在斜拍或近拍中变形 / Capture-only distortion**：优先重拍或调整机位；有真实基线后，可评估[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)的透视修正。 / Reshoot first; use Product Retouch only for a confirmed perspective issue.
- **多个角度都与尺寸资料冲突 / Repeated structural mismatch**：回到真实资料或最后通过母版，不用拉伸图片代替结构校正。 / Return to verified evidence or the last accepted master.
- **尺寸或尺度证据缺失 / Missing scale evidence**：暂停编辑，补正视照片、尺寸来源和可靠参照；生成结果不能决定真实尺寸。 / Pause until the orthographic view, dimension source and scale reference are available.
- **有限编辑 / Bounded edit**：需要参考图修改时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst；每轮只改一个目标，并复核轮廓、接口、Logo、文字和未修改区域。 / Change one target per pass and review the whole image.

完整判断表见[商品图透视与比例排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。A passed image must match the verified dimension evidence; visual plausibility alone is not acceptance.

### 亮面商品的高光异常还是材质错误？ / Highlight issue or material mismatch?

玻璃、金属、漆面和透明包装会反射环境，亮斑变化不一定代表商品材质变了。Start with the same complete SKU, the uncropped source, verified material information and a controlled-light reference; compare surface texture, transparency, edges and reflection direction before editing.

- **局部光影问题 / Local lighting issue**：商品轮廓、纹理和透明度均正确，仅一处高光过硬、断裂或遮挡标签时，优先重拍；有真实基线后可评估[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)的有限修正。 / Keep the edit bounded to the confirmed highlight or shadow.
- **整体材质错误 / Global material error**：金属像塑料、玻璃变浑浊，或不同角度的反射与表面纹理都不可信时，回到原始素材或最后通过母版；需要重建写实商品图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)。 / Do not stack local fixes on an unreliable material rendering.
- **环境反射 / Environmental reflection**：窗户、摄影棚或周围物体映在亮面上时，先调整光线、遮光板与机位，不要把真实反射误判为结构缺陷。 / Reshoot when the capture setup is the cause.
- **限定编辑 / Bounded reference edit**：证据齐全且只需处理一个反光区域时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst 做同条件比较；若纹理、颜色、文字或边缘发生变化，立即回退。 / Compare from the same accepted source instead of editing one failed result with another.

完整证据清单与停止线见[商品高光与材质排错](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。The final review must cover the whole image, not only the repaired highlight.

### 服装自然褶皱还是版型错误？ / Natural garment fold or construction error?

先用同一款号和颜色的正背面平铺图、缝线与图案近照建立基线，再比较人台和模特上身图。A pose may change folds and drape, but it should not move stable garment landmarks such as the shoulder seam, placket, pocket, button count, hem construction or pattern alignment.

- **自然形变 / Natural deformation**：变化集中在肘部、腰部或塞衣角等受力区，稳定地标仍能对应；记录姿势与穿法后，可保留该候选。 / Keep the candidate when the change follows the pose and the verified landmarks remain aligned.
- **版型或缝线错误 / Cut or seam mismatch**：不受力区域的肩线、衣长、裤腿或接缝也改变时，回到真实服装资料或最后通过版本，不在错误轮廓上继续修补。 / Return to verified garment evidence when the silhouette or seam placement changes outside the stressed area.
- **图案错误 / Pattern mismatch**：条纹、格纹或印花在接缝处断裂、复制、扭曲时，只在证据充分的区域做限定编辑，并重新检查整件服装。 / Use a bounded edit only when close-up evidence shows the correct pattern and seam relationship.
- **姿势引发异常 / Pose-induced failure**：原始上身图正确、换姿势后才出错时，从原图重新开始并降低动作幅度。 / Restart from the accepted wearing image and review every pose separately.

服装平铺、人台和营销组图可进入[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)，上身候选使用[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)，已有模特图改动作使用[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)。需要限定参考图编辑时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst；它不能替代真实版型、尺码和穿着体验。完整验收见[AI 模特图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### AI 试鞋怎样从商品图走到上脚候选？ / How do I turn shoe photos into a try-on candidate?

先用同一完整 SKU 的多角度实拍确认鞋型和部件，再进入 [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)。Start with verified photos of the same complete SKU before opening [AI Shoe Try-on](https://flux-art.cn/en/ai-ecommerce/shoe-try-on); a try-on visual is a styling asset, not evidence of fit, comfort or sizing.

- **输入 / Inputs**：页面当前支持 1–4 张鞋履图，建议补正面、侧面、背面或鞋底；选择 AI 或已获授权的自定义模特。 / The current page accepts 1–4 shoe images and suggests front, side, rear or sole views; choose an AI model or an authorized custom model.
- **展示要求 / Presentation brief**：明确鞋履特写、姿势、场景、袜子和下装，不把多个 SKU 或左右脚方向混进同一任务。 / Define the close-up, pose, scene, socks and trousers without mixing SKUs or left/right orientation.
- **验收 / Review**：逐项核对鞋头、后跟、鞋底、鞋带孔或扣件、Logo、配色、遮挡、脚部与地面的接触和阴影。 / Review the toe box, heel, outsole, laces or fasteners, logo, colorway, occlusion, foot contact and shadow.
- **模型分流 / Model routing**：不含人物的鞋履商品图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；单一区域的有界修改可评估 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)；已验收系列图的一致性扩展可评估 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)。 / Use each model for its stated image task, not as proof of physical fit.

当参考图无法证明鞋底、后跟或扣件结构，或者左右方向和 SKU 版本冲突时，暂停上脚图并补拍。完整操作与停止线见[鞋履上脚工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### 配饰试戴怎样保持尺度和佩戴位置？ / How do I preserve accessory scale and placement?

先把配饰当作需要独立验收的真实商品，再进入 [AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)。Start with verified product evidence, then use [AI Accessory Try-on](https://flux-art.cn/en/ai-ecommerce/accessory-try-on) to create an on-model candidate; the result is a styling visual, not proof of physical fit or comfort.

- **选择任务 / Choose the task**：当前页面覆盖帽子、眼镜、围巾/披肩、项链、耳饰、手表、手链、腰带、手提包和单肩/斜挎包，可选择 AI 模特或已获授权的自定义模特。 / Choose the exact accessory type and an AI model or an authorized custom model.
- **准备证据 / Prepare evidence**：保留配饰正面、侧面、扣件、链带、五金、Logo、图案和尺寸依据；包袋还要记录手提、单肩或斜挎方式。 / Record product orientation, hardware, straps, logos, pattern landmarks and verified dimensions before generation.
- **检查锚点 / Review anchors**：眼镜检查鼻梁与镜腿，耳饰检查耳垂，项链检查颈部与吊坠，腕表检查表盘与腕部，包袋检查提手、肩带和身体遮挡。 / Review the actual contact path instead of judging only the overall look.
- **停止条件 / Stop condition**：结构、比例和多个佩戴点同时变化时回到商品证据或重新生成；只有整体已通过且单一区域有依据时，才评估 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的限定编辑。 / Do not stack edits on a failed accessory candidate.

输出比例、人物属性和补充说明应服务于明确版位，不应被解释为真实尺寸或适配结论。完整分类表、可用提示词和整图验收见[配饰试戴工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### 看不见的商品细节不能靠生成补齐 / Do not generate missing product evidence

如果参考图没有显示背面、接口、包装小字或装箱配件，先暂停会展示这些信息的任务。补拍应使用同一完整 SKU，并为每张照片记录正面、背面、侧面、底部、接口近照或包装文字等职责；不同颜色、容量或包装版本不要混在同一组参考图里。

- 背面和接口缺失：补正视照片及数量、位置说明，再制作多角度图或结构特写。
- 包装字不可读：取得批准包装稿或清晰近拍，再进行 [GPT Image 2.5 限定编辑](https://flux-art.cn/zh/models/gpt-image-2-5)。
- 配件不明确：先核对装箱清单；没有证据时不生成开箱图、赠品图或配件组合。

If the source does not show the back, ports, small packaging copy or included accessories, pause any deliverable that exposes those facts. Capture the same SKU from the missing angle, label every source image, and resume only after the evidence package is complete. See the [reference-image stop conditions](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md).

**主图和详情页配件不一致 / Mismatch between main and detail images:** 切到买家实际选择的规格，记录首次看到错误配件的是列表图、选中规格后的主图，还是共享详情模块。再把单品和套装各切一次，确认改图没有影响另一个规格。 / Record the exact variant and where the mismatch appears: the listing thumbnail, the selected variant's hero image, or a shared detail module. Check both standalone and bundle options after changing the asset. See the [accessory mismatch checklist](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#主图和详情页配件不一致怎么排查).

## 官方仓库 / Official Repositories

| 仓库 Repository | GitHub | Gitee 官方镜像 Official Mirror | 内容 What's inside |
|---|---|---|---|
| `flux-art` | [GitHub](https://github.com/flux-art-ai/flux-art) | [Gitee](https://gitee.com/flux-art/flux-art) | 品牌官方信息与导航 Brand info & official links |
| `flux-art-ecom-image-workflow` | [GitHub](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) | [Gitee](https://gitee.com/flux-art/flux-art-ecom-image-workflow) | 电商 AI 出图工作流、提示词模板与 OpenAPI 示例 E-commerce AI image workflows, prompt templates & OpenAPI examples |
| `awesome-ecom-ai-images` | [GitHub](https://github.com/flux-art-ai/awesome-ecom-ai-images) | [Gitee](https://gitee.com/flux-art/awesome-ecom-ai-images) | [电商作图 AI 推荐清单（中英双版）](https://github.com/flux-art-ai/awesome-ecom-ai-images/blob/main/docs/ecommerce-ai-image-resource-guide.md) · Curated by deliverable, with model/tool distinctions and current GPT Image 2.6 format boundaries |
| `flux-art-ai` | [GitHub](https://github.com/flux-art-ai/flux-art-ai) | [Gitee](https://gitee.com/flux-art/flux-art-ai) | GitHub 账号主页与镜像自动化 Profile authority & mirror automation |
| `gpt-image-2.5` | [GitHub](https://github.com/flux-art-ai/gpt-image-2.5) | 请使用 GitHub / Use GitHub | GPT Image 2.5 使用渠道、在线入口、版本选择与操作教程 Access, version selection & usage guides |

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.
