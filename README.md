# 中美欧热点新闻

> 👉 **在线看新闻：https://jztjxxxx.github.io/china-us-europe-hot-news/**
>
> 直接点上面这个链接就能看，不用下载、不用安装。

整合中国、美国、欧洲的热点新闻：数字印象派风格页面（暖米白宣纸底、莫奈式柔和色彩、光斑笔触、手绘波浪装饰），顶部头条、下方按地区分栏，覆盖政治、经济、科技、市场、社会五类，可按地区 / 分类筛选、全文搜索，每天自动更新三次（每 8 小时一次）。用到的风格：digital impressionism（主风格）、shades of off-white（米白纸底）、sketch and scribble（手绘下划线与分隔线）、generative art（背景淡淡的光斑笔触）；未采用 ASCII 与像素、morphing objects、lomo imagery，以及一切赛博朋克元素（深黑底、霓虹、发光、切角、故障重影、数字雨）。

> **English summary:** A static, open-source hot-news page covering China, the US and Europe. Headlines are fetched from public RSS feeds, rendered client-side from `data/news.json`, and refreshed 3 times a day (every 8 hours) by GitHub Actions. No build step, no external fonts; the only external script is the free GTranslate widget (see “翻译 / Translation”).

## 功能

- 头版式版面：头条大标题 + 中国 / 美国 / 欧洲分栏
- 地区页签：全部 / 中国 / 美国 / 欧洲；分类筛选：全部 / 政治 / 经济 / 科技 / 市场 / 社会
- 搜索框：按标题、摘要过滤
- 每条新闻：中文标题、1–2 句中文摘要、来源、发布时间、原文链接（新标签页打开）
- 翻译：搜索框旁“🌐 翻译 / Translate”下拉框，免费 GTranslate 小部件，可把整页翻成 15 种主流语言（见下文“翻译”）
- 页眉显示数据更新时间；响应式布局，手机可正常浏览
- 互动效果（见下文“互动效果”）：头条跑马灯、卡片光晕、滚动模糊淡入、磁吸页签按钮
- 唯一外部依赖：GTranslate 翻译脚本（cdn.gtranslate.net，免费），其余只用系统字体，不加载其他外部字体或 CDN；纯静态页面

## 互动效果

页面有 4 个互动效果，全部用原生 CSS + 原生 JS 实现，没有引入 React、Tailwind 或其他动画库。效果概念参考了 21st.dev 上的同名组件（Marquee 跑马灯、Spotlight Card 卡片光晕、Blur Fade 模糊淡入、Magnetic Button 磁吸按钮），代码是本站自己写的，没有复制它们的源码：页眉下方有一条头条跑马灯（取最新 8 条标题横向无限滚动，悬停暂停）；鼠标移到新闻卡片上时，一圈淡淡的薰衣草蓝光晕跟着光标走；卡片和头条滚进视口时由模糊变清晰淡入（没有 JS 或浏览器不支持时内容默认全部可见，不会卡住）；地区/分类页签在鼠标靠近时朝光标轻移最多 4px、松开后弹回。配色全部沿用本站的印象派粉彩，光晕最高只有 0.12 透明度；触屏设备上光晕和磁吸不启用，减动效偏好（prefers-reduced-motion）下淡入和磁吸不启动、跑马灯停住可手动滚动。

## 翻译 / Translation

页面搜索框旁有“🌐 翻译 / Translate”下拉框，点开选一种语言，整页（标题、头条、新闻标题和摘要、地区与分类页签）就会翻成该语言，原文链接不变，仍跳到原新闻。

用的是免费的 GTranslate 小部件（无需 key、无需注册），支持以下 15 种语言：

中文（简体）、繁體中文、English、Español、Français、Deutsch、日本語、한국어、Português、Русский、العربية、हिन्दी、Bahasa Indonesia、Tiếng Việt、Türkçe

注意：

- **这是唯一的外部依赖。** 页面会加载 `https://cdn.gtranslate.net/widgets/latest/dropdown.js`，需要能访问 cdn.gtranslate.net；打不开时页面本身（新闻）不受影响，只会显示“翻译加载失败”的提示。
- **免费版适用范围。** GTranslate 的免费小部件面向非商业网站（个人网站、教育项目、非营利组织、政府网站等），不限字数和浏览量；商业网站、需要被搜索引擎收录的翻译页面、手动改译文等功能要付费版。本项目是非商业的公开新闻聚合页，符合免费版用途。
- **为什么不用 Google 翻译小部件。** 此前用的 Google 翻译小部件已于 2026-10-01 停止支持，实测在真浏览器里只剩一个“🌐 翻译 / Translate”文字标签、下拉框根本渲染不出来，请求其脚本还会返回 429/验证码页，故已全部移除，改用 GTranslate。
- **动态新闻与漏翻的处理。** 新闻是页面加载后从 `data/news.json` 抓取、由 `app.js` 渲染进 DOM 的。GTranslate 的翻译库自带 DOM 变化监听，新节点加入时会停掉当前一轮、重新走一遍整个页面；但一轮翻完后监听的开关会关掉，之后再有渲染变化就不一定触发，特别是切走地区/分类再切回“全部”时头条是同一条内容重建。另外翻译库只优先翻视口内的节点，视口外的先放一放（约 200px 余量），等滚到附近再翻，而且是分批逐步翻的——所以页脚（页面最底下）和刚好在首屏外的头条，在短时间的检查里没翻完是正常的，不是被跳过了。为此 `app.js` 在每次渲染后开始一轮轮询（首次约 0.9 秒、之后每 2 秒查一次、持续约 90 秒，覆盖翻译库一轮几十秒的时长），切到后台标签页时轮询会暂停——浏览器会节流后台定时器，90 秒可能在切走期间悄悄过期、错过补翻，所以 render 发生在后台时先不启动轮询、只记一个待处理标记，切回前台时重新开始一轮；滚动时也触发检查：只在“已选非中文、翻译库已就绪、上一轮已结束、头条或页脚在视口内却仍是中文原文”时，才用 `__GT.translator.revert()` + `translate()` 强制同一语言重翻（每渲染周期最多两次、每页累计最多 20 次的安全上限；同语言再调 `doGTranslate()` 是空操作，核对过 GTranslate 源码才改成这个办法）。上一轮还在翻时轮询会一直等它翻完再查，不会只查两次就放弃——旧版就是只查两次、每页上限 3 次，实测切分类回“全部”后头条变回中文、105 秒都没再被翻，就是栽在这两点上。已选语言会记在浏览器的 localStorage 里，刷新页面后小部件会自动恢复；新开标签页时页面会先显示中文、再逐步翻过去，这是翻译库分批翻的正常表现。
- **局限（实话实说）。** 机器翻译质量以 GTranslate 为准，专有名词和数字以原文链接为准；强制重翻时会整页先短暂恢复中文再重翻，这是为了补翻漏掉的头条/页脚付出的代价，只在确实看到缺口时才触发。免费版主要翻译视口内及附近的内容，下方卡片要滚到附近才会逐步翻完。想做到每次都稳定、准，就得改用付费翻译 API 在每天更新时预先翻好各语言版本，那是下一步的优化，不是现在这个免费方案。

## 本地使用

直接用浏览器打开 `index.html` 会因为 `file://` 限制读不到 `data/news.json`，请用本地服务器：

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

也可以部署到 GitHub Pages：仓库 Settings → Pages → 选择 `main` 分支根目录即可。

## 手动更新数据

```bash
python3 scripts/fetch_news.py
```

脚本只用 Python 标准库（`urllib` + `xml.etree`），不需要安装任何依赖。它会抓取下方数据源的 RSS，保留近 3 天的条目，按发布时间倒序、去重后取最多 45 条（每地区最多 16 条、每来源最多 10 条），写入 `data/news.json`。选条时保证经济不少于 8 条、科技不少于 8 条、市场不少于 5 条，政治、社会各不超过 12 条；每个地区至少 10 条，且每个地区至少 2 条经济、2 条科技。

## 每天自动更新

`.github/workflows/update-news.yml` 每天自动运行三次，每隔 8 小时一次（UTC 23:30 / 07:30 / 15:30，约北京时间 07:30 / 15:30 / 23:30）：

1. 检出代码，安装 Python 3.12
2. 运行 `python3 scripts/fetch_news.py`
3. `data/news.json` 有变化时自动提交并推送

也可以在仓库 Actions 页面点 **Run workflow** 手动触发。

## 数据源

抓取脚本使用的 RSS（2026-11-08 实测，全部返回 200 且 3 天内有新鲜条目）：

| 来源 | RSS |
| --- | --- |
| 德国之声（中文） | `rss.dw.com/xml/rss-chi-all` |
| 法国国际广播电台（中文） | `www.rfi.fr/cn/rss` |
| 南华早报（综合 / 商业 / 科技） | `www.scmp.com/rss/91,92,36/feed` |
| BBC（亚洲 / 美国与加拿大 / 商业 / 科技） | `feeds.bbci.co.uk/news/…/rss.xml` |
| 卫报（美国 / 欧洲 / 世界 / 商业 / 科技） | `www.theguardian.com/…/rss` |
| 纽约时报（美国 / 世界 / 商业 / 科技） | `rss.nytimes.com/services/xml/rss/nyt/…` |
| NPR | `www.npr.org/rss/rss.php?id=1001` |
| Euronews（综合 / 商业） | `www.euronews.com/rss` |
| 金融时报（科技 / 市场 / 公司 / 全球经济） | `www.ft.com/rss/technology,markets,companies,global-economy` |
| 彭博（市场 / 科技 / 经济） | `feeds.bloomberg.com/markets,technology,economics/news.rss` |
| CNBC（综合 / 科技） | `search.cnbc.com/rs/search/combinedcms/view.xml` |
| CBS News（综合 / 政治 / 经济 / 科技，2026-12-25 新增） | `www.cbsnews.com/latest/rss/main,politics,moneywatch,technology` |

金融时报的 RSS 可正常抓取标题和一句话提要，全文在付费墙后，本站只做摘要聚合并链接原文。

2026-11-07 / 2026-11-08 实测**未采用**的源：

| 来源 | 原因 |
| --- | --- |
| 美联社 AP | 403 / 连接被重置（Cloudflare 拦截） |
| 路透社 Reuters | 401 |
| The Times（泰晤士报） | 返回 200 但内容是 “Verifying Device” 机器人验证页，不是 RSS |
| China Daily RSS、新华社英文 RSS | 404 |
| RFI 经济（英文） | 返回 200 但 3 天内 0 条新鲜内容 |
| BBC 中文 / BBC 欧洲 / BBC 科技（2026-11-07） | 返回 200 但当日无条目（BBC 商业 / 科技频道已于 2026-11-08 采用） |
| 环球时报 outbrain RSS | 返回 200 但内容过期（最新为 10 月） |

## 摘要与分类说明

- 标题与摘要均译为中文，取 RSS 描述的前 1–2 句忠实转述，**不编造事实**。2026-11-07 的首批数据与 2026-11-08 的新一批数据均由人工逐条译为中文；此后每日自动更新由脚本抓取，脚本本身没有翻译服务，英文源的新条目将保留英文原文，以免机器转述失真。
- 地区、分类由标题 + 描述的关键词打分判定，频道明确属于经济 / 科技 / 市场时以频道为准（除非关键词强烈反对）。美中、俄乌这类跨地区新闻按关键词得分、标题中最先出现的地区归类，个别条目的归类可能存在争议，以原文链接为准。**中国栏覆盖中国及亚太地区**（日本、韩国、东南亚、印度、新西兰、澳大利亚等新闻归入该栏）；中东、非洲、拉美等三栏之外的新闻不收录。
- 2026-11-08 生成的新一批数据共 44 条：中国 16、美国 13、欧洲 15；政治 8、经济 8、科技 9、市场 8、社会 11；已全部译为中文（仅人名等专有名词保留原文），并剔除了无实质内容的 Euronews 视频简报、一条以色列新闻，以及一条与英文版重复的 UFC 中文报道。

## 版权

- 本项目代码按 **MIT 许可证**开源（见 `LICENSE`）。
- **新闻内容版权属于原来源**，本站仅做摘要聚合、注明来源并链接原文；如需转载请遵循原来源的授权。
