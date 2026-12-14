<p align="right">
  <a href="README.md"><img src="assets/language-en.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh-active.svg" alt="简体中文" height="28"></a>
</p>

# Semester Desk

给大学生用的一页式看板：把各个课程网站上的截止日期、quiz 和考试汇总到一处，旁边还有一个像备忘录一样的待办清单。

它是一个 [Claude](https://claude.ai) artifact：页面在 Claude 里运行，通过 Claude 的连接器读取 Gmail / Notion，每天由一个 Claude 定时任务同步课程网站。

![Semester Desk（示例数据）](docs/screenshot.png)

## 功能

- **所有截止日期一个列表：** Brightspace、Gradescope、PrairieLearn，加上 syllabus 里的 quiz 和考试日期。多个平台重复的会自动合并。
- **14 天色条：** 每一项对应一条颜色（考试 / quiz / 作业 / project / lab），一眼看出哪天最忙。
- **状态一目了然：** 已交 / 已出分（带分数）/ 未交，带倒计时；3 天内截止标红，7 天内标橙。
- **每一项都能加复习待办：** 可选的建议只来自课程网站上真实存在的材料。
- **待办面板：** 随手写的 *List* 和 *Today* 两栏。把一行（或按住 ⌘ 点选多行）拖进 Today，打勾后按日期收进「已完成 / Done」。
- **未读邮件：** 来自 Gmail，默认折叠。
- **同步：** 每天自动同步一次，也可以点 *Sync now*。网站没显示已交时，会用 Gmail 里的提交回执补上。

## 工作原理

```
课程网站 ──(你已登录的浏览器，只读脚本)──► Claude 定时任务 ──► artifact 数据库
Gmail / Notion ──(Claude 连接器，只读)──────────────────────► 页面
```

- `index.html`：页面本身。读取 artifact 数据库（`sources/*`、`desk/memo`、`todos/*`），并调用 Gmail 和 Notion 连接器。
- `sync/*.js`：定时任务在各个课程网站里运行的脚本，用的是你已经登录的状态，只读取内容。
- `sync/sync-task-prompt.md`：定时任务的 prompt。

## 搭建步骤

需要一个支持 artifacts、连接器和定时任务的 Claude 套餐，以及 Claude 桌面 app（同步要用你电脑上的 Claude 内置浏览器）。

1. **修改 `CONFIG`**，在 `index.html` 里 `<script>` 的开头：学期名、开学第一个周一、课程代码（最多 4 门有颜色），Notion 页面 id 可选。
2. **发布页面**，对 Claude 说：*“Publish index.html as an artifact with these capabilities”*：
   ```json
   {
     "db":  { "rules": [{ "path": "", "write": "admin" }] },
     "mcp": { "servers": [
       { "server": "Gmail",              "tools": ["search_threads"] },
       { "server": "Notion",             "tools": ["notion-fetch"] },
       { "server": "Claude Code Remote", "tools": ["fire_trigger"] }
     ] }
   }
   ```
   不用 Notion 的话，把 Notion 那一项删掉。在 Claude 的连接器设置里连上 Gmail（和 Notion）。
3. **登录课程网站**，在 Claude 桌面 app 的内置浏览器里登录一次。同步不会帮你输密码；如果某个网站退出登录了，会提示 “sign-in needed”。
4. **创建定时任务**，用 `sync/sync-task-prompt.md`（填入 artifact 链接和学校网址，贴上脚本），设成每天在你的电脑上运行，再把它的 id（`trig_…`）填进 `CONFIG.syncTaskId`，这样 *Sync now* 才能用。最后重新发布页面。
5. 在 Claude 里打开页面。第一次同步之前，显示的是明确标注的示例数据。

### 适配你的学校

- Brightspace：改网址；如果课程代码格式不同，再改 `sync/brightspace.js` 里的 `COURSE_RE`。
- PrairieLearn：循环开头的课程代码正则默认是 CS 课，按需修改。
- 其他系统（Canvas、Moodle 等）：写一个返回 `{courses, items}` 的脚本，items 的格式是
  `{source, course, name, due (ISO), kind: "assignment"|"quiz"|"exam", status, note, url}`，再加进 prompt。
- Notion（可选）：解析器读取 `## COURSE-CODE …` 标题下面的表格，单元格里要有 `10/14` 这样的日期。

## 使用须知

- **仅供个人、只读使用。** 脚本只读取你登录后本来就能看到的页面，不提交、不修改、不下载，也不接触密码。自动访问之前，请确认学校的 IT 政策和各平台的条款。
- **数据留在你自己的账号里。** 同步的内容和待办存在你的 artifact 的私有数据库里。不要把导出的数据提交到仓库（`.gitignore` 已排除 `*.json`）。
- 日期和状态的准确度取决于来源页面和上一次同步，截止前请务必到原网站再确认。
- 与 Anthropic、D2L/Brightspace、Gradescope（Turnitin）、PrairieLearn 均无关联。

## 许可证

MIT，见 [LICENSE](LICENSE)。
