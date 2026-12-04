---
name: 飞书岗位提取与微信群分享
description: 从飞书表格/多维表格提取指定日期发布的岗位，逐条生成可发微信群的岗位分享文案（含公司简介、招聘岗位、地点、投递链接）。用户给飞书表格链接并要求「提取某天岗位」「整理岗位发微信群」「每个岗位一条文案」时使用。
---

# Skill: 飞书岗位表提取与微信群分享文案

把飞书表格（多维表格/表格视图）里指定日期发布的岗位提取出来，逐条生成可直接复制发微信群的岗位分享文案。

## 何时使用

用户给出飞书表格链接，并提出类似需求：

- 「找 11 月 27 号发布的岗位」
- 「收集岗位信息，发到微信群分享」
- 「每个岗位一条文案，带公司简介、招聘岗位、投递链接」

## 前提与边界

- 需要浏览器工具（browser），用页面上下文发请求。
- 公开表格在**未登录**状态下也能读；若接口返回 `Login Required`，先让用户在浏览器里登录。
- 不要为了这个任务去装 lark-cli / 走 OAuth（配置复杂、scope 易被数据安全策略拦截），除非用户明确要求。
- 本 skill 是个人工作流辅助，不依赖具体表格 ID；**不要硬编码 token/tableId**，按下面的发现流程获取。

## 步骤一：定位表格、视图与接口

1. 用浏览器打开用户给的链接，等待表格渲染完成。
2. 从 URL 读取 `sheet=`、`table=`、`view=` 参数；URL 里没有就从网络请求里找。
3. 在浏览器网络请求中定位两个接口（把 `{base}` 换成实际 base token）：

   - `POST https://<host>/space/api/bitable/{base}/tablesv3/` — 字段元数据
   - `GET  https://<host>/space/api/v1/bitable/{base}/records?tableId=...&viewId=...&offset=0&limit=3000...` — 记录

4. 两个接口的 payload 都是 **gzip 压缩后再 base64**，在页面上下文里这样解码：

   ```js
   const bytes = Uint8Array.from(atob(b64), c => c.charCodeAt(0));
   const json = JSON.parse(
     await new Response(
       new Blob([bytes]).stream().pipeThrough(new DecompressionStream('gzip'))
     ).text()
   );
   ```

## 步骤二：读取字段映射

调用 `tablesv3`（POST body 示例）：

```json
{
  "tableIDList": ["<tableId>"],
  "tablePartitionFlagList": [0],
  "tablePartitionForNoRankFlagList": [],
  "encodingProtocol": { "compression": 1, "serialization": 0 }
}
```

从响应的 `fieldMap` 得到：

- `fldXXX` → 字段名（例：`更新时间`、`企业名称`、`所属行业`、`招聘信息链接`）
- 单选字段的 `property.options[].id` → 选项名（例：国企 / 私企 / 外企 / 银行）

**按 `name` 找字段，不要硬编码 `fldXXX`。**

## 步骤三：拉全量记录并按日期筛选

1. 分页请求 `records`，`offset` 依次为 `0, 3000, 6000...`，直到累计条数达到响应里的 `tableRecordNum`。
2. 日期字段（时间戳，毫秒）按表格时区 `Asia/Shanghai` 转字符串：

   ```js
   new Date(ts + 8 * 3600 * 1000).toISOString().slice(0, 10)
   ```

3. 按用户给的日期（如 `2026-11-27`）筛选。
4. 注意：`recordMap` 的对象键顺序**不等于界面行顺序**；按日期值筛选，不要只取前 N 行。

## 步骤四：生成单条微信群文案

模板（每条之间空一行，纯文本）：

```text
【{性质}·{公司名}】{届别}{批次}正在进行中！

【公司简介】
{1-2 句，来自投递链接原文}

【招聘对象】
{招聘对象}应届毕业生

【招聘岗位】
{具体岗位名，顿号分隔，末尾加“等”}

【工作地点】
{城市}

【投递链接】
{原始链接}
（点击链接，选择对应岗位投递～）
```

规则：

- **性质**取自表格「所属行业」列，归一为 `国企 / 私企 / 外企 / 银行`；缺失时按常识保守判断，不确定就不加标签。
- **公司简介和招聘岗位必须来自投递链接原文**（用 webfetch 打开）。抓不到或打不开就写「详见链接公告」，**绝不编造具体岗位名**。
- URL 原样保留，包括 `mp.weixin.qq.com/s/xxx` 短链和带 `search_click_id` 等长参数的链接。
- **不要写「内推」「当天投递效率更高」等没有依据的话术**；我们没有内推码。
- 若表格里批次不是秋招（如春招提前批），标题里如实写，例如「2027届春招提前批正在进行中！」。

## 步骤五：落盘与自检

- 写入工作区 UTF-8 文本文件，例如 `YYYY年M月D日岗位-单条分享文案.txt`。
- 用 Node 脚本读写，**不要用 PowerShell 直接输出中文**（终端会乱码）。
- 自检清单：
  - 文案条数 == 筛选出的岗位数；
  - 每条标题都有性质标签；
  - 没有「内推」字样；
  - 每条都有投递链接。

## 已知坑（本次实战踩过）

- 浏览器 `evaluate` 的 script 若写在 JS 模板字符串里，`\n` 会被外层提前转义成真实换行，导致语法错误「missing ) after argument list」。改用 `String.fromCharCode(10)`。
- Node 侧直接 `fetch` 飞书接口会返回 `Login Required`：认证 cookie 是 httpOnly，浏览器 `document.cookie` 拿不到。必须在浏览器上下文里 fetch。
- 公司名本身含间隔号（如「三亚·亚特兰蒂斯」），批量打标签时不要用「含 `·`」判断已处理，会漏掉。
- 表格里同一家公司可能写法不精确（如把岗位方向写进公司名），以投递链接原文的公司名和岗位名为准。
- **微信推文里图片版正文占比极高**（实测 66 条里近 50 条整篇只有截图）。这类文章 webfetch 和浏览器 `#js_content.innerText` 都只能拿到标题：`body.innerText` 仅几十字、`#js_content` 里全是 `<img>`。开抓之前先跟用户说清预期，简介和岗位只能写「详见链接公告」，不要为了填满而编造。判断方法：`document.querySelectorAll('#js_content img').length` 很大且 innerText 为空。
- 条数多（60+）时按 6–9 条一批拆给子 agent 并行抓，每个子 agent 只回传一行 `公司名 | 状态 | 简介 | 岗位 | 对象`，避免原文淹掉主上下文；主上下文只保留元数据（性质/批次/城市/链接）和汇总结果。
- 抓回来要交叉核对三件事，并把不一致的条目单独放到「发之前先确认」区，不要混进可直接发的文案：原文是不是**社招**、届别是不是登记的那个届、链接是不是官网职位搜索页而不是具体推文。
- **表格的链接列会串行**：实测「中国电科 50 所」的链接打开是 55 所的推文，「55 所」的链接打开是中国网安/30 所的推文，30 所自己又没填链接。所以必须比对「原文标题里的单位名」和表格登记名，不一致就按错链处理、单独列出来，不要直接照抄链接发出去。
- 表格的选项字段（所属行业、招聘类型批次）里混进了大量脏选项，比如「秋招」被记在行业字段、「国企/外企/私企」被记在批次字段。按 option id 反查名称时会命中错字段，必须**按字段逐个取选项表**，不要全局扫一遍 option id。
- 一次抓 70 条按 7 批 × 10 条派给子 agent 最稳，回传单行；主上下文只留元数据，最后用生成脚本统一套模板，避免手写 70 段文案。

## 移植 / 安装

本仓库的技能在 `skills/<skill-id>/`。OpenCode 只扫描 skills 根目录下的一级子目录，所以不要把技能再套进分类目录。

Windows（仓库在 `D:\apps\skills`）：

```cmd
mklink /J "%USERPROFILE%\.config\opencode\skills" "D:\apps\skills\skills"
```

POSIX：

```bash
ln -s /path/to/skills/skills ~/.config/opencode/skills
```

也可把 `skills/job-share/` 目录单独复制到任意项目的 `.agents/skills/` 或 `.opencode/skills/`。
