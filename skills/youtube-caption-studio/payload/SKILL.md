---
name: youtube-caption-studio
description: "借助 AI 把一条YouTube链接或已复制的字幕，做成能说的中文口播稿和复刻结构。给公开视频或你已经复制的文稿，就能拿到口播中文和顺着原片的复刻节拍。这个视频字幕和字幕提取工作流会读YouTube字幕，也可以按需要读评论，或直接用你粘贴的字幕，写成YouTube字幕和YouTube文稿上的口播复刻。适合视频字幕、字幕提取、YouTube字幕、YouTube文稿和口播复刻。"
---

# 视频字幕提取

交付物是一份中文口播稿和复刻结构，从字幕写成。一次完全不查询的运行也是完整运行——粘贴过来的文稿就够用。

## 适用范围与相邻路线

这条路线是：一条 YouTube 链接或一份文稿、可选的公开字幕、一份带复刻节拍的中文口播稿。适用于需要按片子已经说过的话做口播复刻。

字幕只在目录返回它们时才存在。做成一条视频复刻，归拆片重做工作流。

## 输入与默认值

硬输入是一条 YouTube 链接。用户已经复制的文稿也够用。

对话里已经说过的语言、受众，以及这次复刻用来干什么，直接复用。若跑查询，默认用字幕；除非用户要求，否则不读评论；交付物固定两块：中文口播稿和复刻结构。优先用中文字幕轨。源片不是中文时，默认译出中文口播稿。把这些默认值说出来，而不是拿去问。

用户想从公开 YouTube 链接读字幕时，这个软件包可以查询，见查询字幕（references/caption-lookup.md）。每一次查询都是付费的、可选的，并且在跑之前单独确认。平台的白名单里没有操作，就没有查询——用用户粘过来的内容继续。没有查询时，就根据粘贴的文稿写口播，而不是去编造片子说了什么。

## 标准流程

用户带来的文稿就能免费写成口播稿。唯一的付费调用是一次可选查询，而且只有用户主动要求、并确认过它自己的价格之后才会发生。先出稿，再分章、标说话人，再抽出钩子与留存结构。复刻交的是结构，不只是译文。

**在写口播稿之前，只有用户主动要求时才做：**读一条 YouTube 视频的字幕，以及可选的一页评论，见查询字幕（references/caption-lookup.md）。用户已经粘贴了文稿时就跳过查询。

1. **收齐那些话。** 来自字幕载荷，或来自用户粘贴的文稿。来源要标明——查到的带着读取时间，用户提供的标成用户提供。
2. **写中文口播稿** 和复刻结构，见写口播稿（references/script.md）。
3. 文案允许免费改一版。
4. 交付口播稿和复刻结构。若跑过查询，还要交付任务 ID、终态，以及 `billing.net_charged_credits`。查询没有模型、尺寸或时长可报。

## 需要确认的决定

每一次查询都在跑之前单独确认，没有例外。说明将要读什么、对应哪一个操作、`beatra.social.tools.get` 刚刚返回的积分价格，以及计划里一共几次查询，每一页算一次。停在这里，用户已经粘过来的内容仍然能写出一份能用的口播稿。

以下同样要确认，而不是自己决定：一次 60 积分的字幕读取、读字幕前先读视频信息、一页评论、在语言列表之后再读一次字幕，以及查询已经跑过之后的任何改动。每一个改动过的参数都是新的付费工作，需要新的请求标识和重新批准。

查到的句子标成查到的，并带上读取日期。用户提供的句子继续标成用户提供。缺的文稿就说缺。不要编造字幕或粘贴里没有的口播句。某个节拍为什么该留仍然是推断——标成推断，并给出证据。

## 执行

所有远程 Beatra 工具只通过随包的 `scripts/mcp_client.py` 调用，工具名作为命令行参数，工具的参数以 JSON 从标准输入传入：

```text
printf '%s' '{"query":"captions","platform":"youtube","capability_family":"captions"}' | python3 scripts/mcp_client.py call beatra.social.tools.search
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为回退。每一个逻辑上的付费请求，给它一个稳定且不透明的 `client_request_id`，并且只提交一次。

## 交付与复核

交付中文口播稿和复刻结构。若跑过查询，交付返回的载荷、`task_id`、终态，以及 `billing.net_charged_credits`。不要去找解析后的模型或生成出来的媒体文件。只报告任务真正返回的事实。

## 恢复

任务 ID 丢失时，用 `beatra.tasks.list` 列出可能的任务，用 `beatra.tasks.get` 核对匹配项，然后在同一个 `client_request_id` 下重放逐字节一致的参数。只写重放这一半，就等于授权一次重复扣费。

查询失败时，保留 `error.code`，并阅读 `error.message` 里的平台措辞。只有当那条消息点名了某个字段或 ID 时才改参数，然后换一个新的 `client_request_id`。否则保持同一个 ID 和同一份载荷。不要建议换模型。

## 按任务查阅参考

- 读一条 YouTube 视频、它的字幕或评论，每次查询要花多少，以及句子如何标注来源：查询字幕（references/caption-lookup.md）
- 写成中文口播稿和复刻结构：写口播稿（references/script.md）
- 确切载荷、确认、翻页与恢复：字幕工作室工作流（references/workflow.md）
- 首次安装或授权过期：安装与认证（references/installation-and-auth.md）
- 不计费的软件包注册：安装注册（references/installation-registration.md）
- 任务轮询、产物与结果字段：任务与结果（references/tasks-and-results.md）
- 余额、校验与结构化错误：计费、错误与恢复（references/billing-errors-and-recovery.md）
- 随包客户端连不上时：随包 MCP Client 连接诊断（references/mcp-connection.md）
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除软件包或共享凭据：卸载与断开连接（references/uninstall-and-disconnect.md）

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
