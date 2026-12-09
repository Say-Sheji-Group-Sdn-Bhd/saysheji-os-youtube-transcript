# YouTube 逐字稿 · YouTube Transcripts
**把一个 YouTube 频道里你关心的影片，一次过抓成干净好读的 markdown 逐字稿，不用一部部看。**
**Pull the videos you care about from any YouTube channel into clean, readable markdown transcripts, without watching them one by one.**

> Saysheji OS · saysheji-os-youtube-transcript

## 中文

### 它帮你做什么
- 想知道某个创作者对一个主题讲过什么，不用花几十个小时看影片，直接读文字。
- 按标题关键字和日期范围筛选，抓之前先给你看名单，你确认了才开始。
- 每部影片存成一个 `日期-标题.md` 文件，开头有标题、日期、网址、频道，丢进 Obsidian 或交给别的 AI 都可以。
- 可选：指给它你现有的笔记文件夹，它会写一份摘要，告诉你哪些影片是真的新东西、哪些你早就知道。
- YouTube 挡你的时候，它有两种办法：放慢速度，或借用你浏览器里已登入的 YouTube。

### 适合谁 / 不适合谁
适合：要研究一个频道、整理学习资料、或被太多影片淹没想先筛一轮的人。
不适合：要下载影片本身的人（它只拿文字和资料，不下载影片）；没有字幕的影片或会员专属影片，它拿不到内容，只会留一个标明「拿不到」的文件。

### 装之前要有
- Claude Code。
- `yt-dlp`：用来读影片资料。Mac 上可以 `brew install yt-dlp`。
- `markitdown`（加 YouTube 扩充）：`pip install 'markitdown[youtube-transcription]'`，引号要保留。少量抓取时可以不装，它会自动改用 `yt-dlp`。
- 它开始前会先检查，缺什么会告诉你怎么装。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令：

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-youtube-transcript
```

### 装好之后怎么开始
在新的 Claude Code 对话里说：**"grab YouTube transcripts"**。

它会一步一步问你：哪个频道、什么关键字和日期范围、存到哪个文件夹、要不要跟你的笔记比较、用哪种方式应付 YouTube 的限制。每一步你确认了才往下走。

### 它不会做的事
- 不下载影片，只读影片资料和字幕。
- 你没确认影片名单之前，不会开始抓。
- 已经存在的文件不会覆盖，直接跳过。
- 抓不到的影片不会假装有内容，会留一个标明 `transcript_available: false` 的文件，告诉你怎么重抓。
- 用浏览器登入资料时，只在你选了这个方式、说了是哪个浏览器之后才用。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

## English

### What it does for you
- Find out what a creator has said on a topic by reading, instead of spending dozens of hours watching.
- Filter by title keywords and a date range; it shows you the list before fetching anything and waits for your yes.
- Each video lands as one `date-title.md` file with title, date, URL and channel at the top, ready for Obsidian or another AI tool.
- Optional: point it at your existing notes folder and it writes a summary of which videos are genuinely new to you and which you already cover.
- When YouTube blocks you, it has two ways through: slow down, or use the YouTube login already in your browser.

### Who it is for
For: anyone researching a channel, building study material, or drowning in videos and wanting a first sort.
Not for: anyone who wants the videos themselves (it fetches text and metadata only, no video download). Videos with no captions, or members only videos, cannot be read; it leaves a file marked as unavailable instead.

### Before you install
- Claude Code.
- `yt-dlp`, for video metadata. On a Mac: `brew install yt-dlp`.
- `markitdown` with its YouTube extra: `pip install 'markitdown[youtube-transcription]'`, keep the quotes. For small pulls you can skip it; the skill falls back to `yt-dlp`.
- It runs a check before starting and tells you exactly what is missing.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt and paste it into Claude Code.

Or run it yourself:

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-youtube-transcript
```

### Start using it
In a new Claude Code session, say: **"grab YouTube transcripts"**.

It walks you through it one question at a time: which channel, which keywords and dates, which folder, whether to compare against your notes, and how to handle YouTube's limits. Each step waits for your confirmation.

### What it never does
- It never downloads the videos, only metadata and captions.
- It never starts fetching before you confirm the video list.
- It never overwrites a file that already exists; it skips it.
- It never pretends a transcript exists. A failed video gets a file marked `transcript_available: false` with a note on how to retry.
- It only uses your browser login if you choose that option and name the browser.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
