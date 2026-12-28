<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lockup-horizontal-dark.svg">
    <img src="./assets/lockup-horizontal.svg" alt="Kettu" width="280">
  </picture>
  <br>
  卡片
</h1>

<h3>智能体在回复里能画的东西。</h3>

<p>
  <b>Kettu 市场</b>的官方卡片（<code>@kettu-labs</code>），以及怎么自己做一张。
</p>

<p>
  <a href="#官方卡片"><b>官方卡片</b></a> ·
  <a href="#做一张卡片">做一张卡片</a> ·
  <a href="https://github.com/KettuAI/Kettu">桌面应用</a> ·
  <a href="https://www.kettu.sh">官网</a> ·
  <a href="./README.md">English</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cards-dark.png">
  <img src="./assets/cards-light.png" alt="十二张官方卡片" width="788">
</picture>

</div>

在 [Kettu](https://github.com/KettuAI/Kettu) 里，智能体在回复中写一小段 `ui` 块，数据是一张 Markdown 表格，Kettu 边写边把它画成卡片。核心内置 9 种（8 种按需触发 + `table` 兜底），市场里还有更多：装上以后，用得上的时候智能体会自己用。

## 官方卡片

| 卡片 | 做什么 |
| --- | --- |
| [甘特图](./gantt) | 安排带起止日期的任务 |
| [任务看板](./board) | 按状态整理任务或 issue |
| [优先级矩阵](./matrix) | 按两项打分给想法、任务或风险排先后 |
| [耗时分解](./trace) | 说明一次请求、构建或页面加载的时间花在哪 |
| [接口说明](./api) | 介绍 HTTP 接口 |
| [表结构](./schema) | 讲解数据表和它们的关系 |
| [目录树](./tree) | 列出文件夹里的文件，或一个方案要改哪些文件 |
| [增减瀑布图](./waterfall) | 解释一个总数为什么涨了或跌了 |
| [漏斗](./funnel) | 跟踪流程里每一步还剩多少 |
| [热力图](./heatmap) | 同时按两个方向比较一个数字，比如星期和时段 |
| [日历](./calendar) | 给出一个月里每天的一个数字 |
| [小测验](./quiz) | 出题考用户，或帮用户练习、记忆 |
| [时间线](./timeline) | 按时间排列事件，或画出一天的日程、空档和冲突 |
| [检查结果](./checks) | 汇总测试、构建或审查结果，带状态条并折叠通过项 |
| [阶段进度](./steps) | 用进度条和竖向步骤轨展示分阶段工作的进展 |
| [要点清单](./points) | 带编号的要点、原因或结论清单，可附简短数据 |
| [信息表](./facts) | 以双栏键值网格展示服务器、订单或配置详情 |
| [待办清单](./todo) | 列出需要用户手动执行的步骤与可复制命令 |
| [草稿](./draft) | 可直接编辑、复制或确认发送的邮件、通知或公告草稿 |
| [文件改动](./files) | 展示提交、PR 或外部对比的文件改动与增删条（不替代每轮原生 diff） |
| [链接列表](./links) | 汇总 PR、Issue、文档或参考链接，带状态标签与复制 |
| [代码讲解](./code) | 带行号的简短代码片段，与逐行要点注解联动高亮 |

在 Kettu 的**市场 › 卡片**里安装。

## 做一张卡片

最快的办法是让智能体做：它在回复里画出一个小程序后，点上面的**存成卡片**；或者在卡片页点**自己做一张**。想自己动手，一张卡片就是一个文件夹：

```text
my-card/
├── card.json    是什么，什么时候用
├── card.html    怎么画，不超过 512 KB
├── sample.md    一段 `ui` 块，填上真实内容
├── README.md    可选：市场条目页的介绍；中文写在 README.zh-CN.md
└── assets/      可选：图片和字体
```

### `card.json`

```json
{
  "format": 1,
  "id": "gantt",
  "version": "1.0.0",
  "name": { "en": "Gantt chart", "zh-CN": "甘特图" },
  "description": { "en": "Tasks as bars over time, with today and milestones." },
  "use": "lays out tasks with start and end dates",
  "columns": ["Task", "Start MM-DD", "End MM-DD", "Owner", "Status"],
  "options": [{ "name": "today", "about": "The day to mark as today, as MM-DD" }],
  "license": "MIT"
}
```

- `use` 和 `columns` 是给智能体看的。`use` 用简单的英文接在 “when the reply ...” 后面，不超过 100 个字符，写什么情况下用，不写它有多好。
- `columns` 按顺序对应，最多 10 列。智能体会用用户的语言写表头。
- `options` 是 `title` 和 `note` 以外，这张卡片自己的设置。
- `name` 和 `description` 是给人看的，可以直接写文字，也可以按语言分开写。

### `sample.md`

市场里的封面和卡片页都用它画出来。

````markdown
```ui gantt
title: The release is ready on January 9
today: 12-25
| Task | Start | End | Owner | Status |
|---|---|---|---|---|
| New checkout | 12-15 | 12-23 | Lin | done |
| Payments | 12-22 | 12-31 | Theo | running |
```
````

### `card.html`

一个页面，样式和脚本都写在里面。页面自己不带内容，显示的东西全部来自表格。

```html
<div id="card"></div>
<script>
  const box = document.getElementById('card')
  kettu.card.on('data', (d) => {
    box.replaceChildren(
      ...d.rows.map(([name, what]) => {
        const row = document.createElement('p')
        row.textContent = `${name}: ${what ?? ''}`
        return row
      }),
    )
  })
</script>
```

| | |
| --- | --- |
| `kettu.card.on('data', draw)` | 给出 `{ title, set, columns, rows, done, value, narrow, language }`，回复每多写一行就再给一次，最后一次带 `done: true`。每行是一组文字。 |
| `kettu.card.on('theme', changed)` | 切换了浅色或深色。颜色变量会自己跟着变，只有 canvas 需要它。 |
| `kettu.card.send(text)` | 替用户发一条消息，只在用户点击时有效，消息里会写明来自哪张卡片。 |
| `kettu.card.keep(value)` | 记住一个值，下次从 `value` 拿回来。 |

- 标题、边框和右上角的工具由 Kettu 画，高度也由它跟着内容调。
- 宽度在 300 到 1100 像素之间，`narrow` 为 true 时请换成窄的排法。
- 颜色用主题变量：`--text-primary`、`--text-secondary`、`--text-tertiary`、`--bg-surface`、`--bg-subtle`、`--border-default`、`--border-subtle`、`--link`、`--success`、`--warning`、`--danger`，对应的底色如 `--success-tint`，以及画数据用的 `--series-1` 到 `--series-6`。
- 它在沙箱里运行，没有网络，读不到文件，也碰不到 Kettu 的其他部分。
- 没安装、停用了、出错，或者三秒内什么都没画出来时，回复里显示的是它的那张表格。

### 试用和发布

**市场 › 卡片 › 添加**可以装一个文件夹。在**市场 › 已安装 › 卡片**里用自己的名字发布，Kettu 会先检查，并告诉你要改什么。

## 参与

这个仓库只放官方卡片。你自己的卡片请从你的文件夹或仓库发布，不用在这里提 PR。发现问题或有想法，欢迎用任何语言提 [issue](https://github.com/KettuAI/cards/issues)。

[MIT](./LICENSE)
