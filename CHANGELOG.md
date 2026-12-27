# 版本升级记录 · Changelog

每条先中文、后英文，两段一一对应，条目数相同。

Each release lists the same items twice — Chinese first, then English. The two lists map one to one.

---

## 1.9.2 · 2026-12-27

**中文**

- **预览栏直接看 Excel / Word**：xlsx 显示表格网格（行号列标、多工作表页签切换），docx 显示文档正文（标题、加粗、列表、表格），不再只给首页缩略图；空表/坏文件/超大文件有明确提示
- **空格键快速查看**：选中 xlsx / docx 按空格弹出独立的快速查看窗口，再按空格或 Esc 关闭（参考 Finder Quick Look / Arke）；其他文件类型不抢空格
- 修复：快捷方式（.lnk）的 F2 改名框比普通文件大一圈——按带 .lnk 的名字找名字块落空，退回到了整个条目区域
- 修复：改名框收掉后名字气泡立刻弹出来，看着像改名框没消失（改名成功后 1.4 秒内压住 ToolTip）
- 修复：同一格内原地拖动文件会变成「名字 副本1」（实际只改了名、没有副本）——同目录里没按 Ctrl 的拖动现在是空操作，只有 Ctrl 拖动或粘贴才生成副本

**English**

- **Excel / Word content in the preview pane**: xlsx shows a real table grid (row/column headers, sheet tabs to switch), docx shows the document body (headings, bold, lists, tables) instead of a first-page thumbnail; empty sheets, corrupt files and oversized files get clear messages
- **Space-bar quick look**: with an xlsx / docx selected, press Space to open a separate quick-look window; press Space again or Esc to close (after Finder Quick Look / Arke); other file types keep Space for the list
- Fixed: the F2 rename box for a shortcut (.lnk) was much larger than for a normal file — it looked for the name block by the name including .lnk, missed, and fell back to the whole item bounds
- Fixed: after a rename the name tooltip popped up at once, looking like the edit box had not gone away (tooltips are now suppressed for 1.4 s after a successful rename)
- Fixed: dragging a file a little inside the same pane turned it into “name copy1” (a rename only, no actual copy) — a same-folder drag without Ctrl is now a no-op; only Ctrl-drag or paste creates a copy

---

## 1.9.1 · 2026-12-18

**中文**

- **照片墙改成列式瀑布流**：列宽固定、每张图按自己的宽高比定高，条目放进当前最矮的列；列数用 `floor` 算（列宽不小于目标值），缝 2px；宽高比限幅 1:3…3:1，未知按 4:3；EXIF 方向 5–8 交换宽高；宽高比缓存落盘（重启不重读）
- **RAW 直接预览**：不装微软 Raw Image Extension 也能看 ARW / CR2 / CR3 / NEF / DNG / ORF / RW2 / PEF / RAF 等——从 RAW 里抠内嵌 JPEG 预览（TIFF IFD 的 JpegInterchangeFormat / JpegFromRaw / JPEG strip、RAF 头偏移、CR3 的 PRVW box），只认基线/渐进 JPEG（排除传感器数据的无损 JPEG），按 RAW 自身方向旋转
- **缩略图磁盘缓存 256MB**：同文件同尺寸重启后直接命中；有透明通道存 PNG、不透明存 JPEG，超限按最近使用时间淘汰
- 修复：中图标视图里 .json / .txt / .db 等通用图标背后出现**黑框**（透明图标被压成 JPEG，透明区变黑；现在有 alpha 存 PNG，旧缓存自动失效）
- 修复：搜索只认文件名，路径里碰巧含关键词的文件不再出现在结果里
- 修复：点几下再点搜索框，最大化窗口会还原成小窗（拖动还原状态泄漏）
- 修复：弹出 U 盘前先把打开该盘的标签挪回系统盘，弹完不再跳回主页
- 新增：右键菜单「复制文件地址」（Win10 也有，多选时一行一个路径）
- 修复：快捷方式（.lnk）在 QuadCut 里重命名时去掉「快捷方式.lnk」会变成普通文件——现在输入框和资源管理器一样不显示 .lnk，提交时自动补回
- 修复：预览栏选中快捷方式 / 换过图标的目录时在 UI 线程同步问 shell，目标不可达会卡到「未响应」——现在缓存命中才同步，其余放后台；配置写盘改为先写临时文件再替换；卡顿日志的面包屑用完归零

**English**

- **The photo wall is now a column masonry**: fixed column width, each picture as tall as its own aspect ratio demands, items dropped into the shortest column; column count uses `floor` (columns never narrower than the target), 2 px seam; aspect clamped to 1:3…3:1 with 4:3 as the unknown fallback; EXIF orientations 5–8 swap width and height; the aspect cache is persisted to disk so restarts don't re-read headers
- **RAW previews without any codec pack**: ARW / CR2 / CR3 / NEF / DNG / ORF / RW2 / PEF / RAF and friends show their embedded JPEG preview (TIFF IFD JpegInterchangeFormat / JpegFromRaw / JPEG strips, the RAF header offset, CR3's PRVW box); only baseline/progressive JPEGs count (sensor lossless JPEGs are rejected) and the picture is rotated by the RAW file's own orientation
- **A 256 MB on-disk thumbnail cache**: same file, same size, instant after a restart; transparent images are stored as PNG, opaque ones as JPEG, evicted least-recently-used
- Fixed: generic document icons (.json / .txt / .db …) showed a **black square** behind them in the medium-icon view (transparent icons were flattened into JPEG; they are PNG now and old cache entries are ignored)
- Fixed: search matches file names only — a path that merely contains the keyword no longer brings the file up
- Fixed: clicking the search box after a few clicks shrank a maximised window back (a stale drag-to-restore flag)
- Fixed: ejecting a USB drive first moves tabs pointing at it back to the system drive, so the pane no longer falls back to the home page
- Added: **Copy as path** in the context menu, on Windows 10 too (one path per line when several are selected)
- Fixed: renaming a shortcut (.lnk) in QuadCut after removing “ - shortcut.lnk” turned it into a plain file — the edit box now hides .lnk like Explorer does and appends it back on commit
- Fixed: the preview pane asked the shell for icons synchronously on the UI thread when a shortcut or a custom-icon folder was selected, which could hang until Windows reported “not responding” if the target was unreachable — cached icons are still shown at once and the rest are fetched in the background; the config is written to a temp file first; the stall-log breadcrumb resets when an operation ends

---

## 1.9 · 2026-12-13

**中文**

- **照片墙（重大更新）**：「预览图」视图改成一面照片墙——每张图按原比例铺满整行，缝只有 1px，不裁切、不留白；文件夹与文档保留图标加一行名字，照片本身不写字；缩略图解码前摆淡色的山峰与太阳（RAW 读不出预览也不铺系统蓝图标）；选中改为橙线内描边；滚动/宽度变化时视线不跳
- **窗口最小尺寸修好**：无边框窗口原来能拖成 250×270 的小方块，现在卡在 900×460（按 DPI 换算）
- 新增第五套配色「樱粉」：淡粉底 + 柔紫强调；配色入口收成一个圆点下拉菜单，图标是三条斜色带
- AI 图信息扩展：JPEG / TIFF 的 EXIF UserComment、WebP 的 EXIF 与 XMP、NovelAI 的双层 JSON 都能读了，A1111 的 `Civitai resources:` 不再混进提示词
- 地址栏改成面包屑；搜索三合一（通配符与 `;` 多条件进全局搜索）
- 标签激活态定稿：圆角 + 顶部橙线 + 淡色底；跨格点标签一次就中
- 复制当前地址改成前后两份文本文件；预览栏那条 100% 提示只在图片上出现

**English**

- **Photo wall (major update)**: the "preview" view is now a photo wall — every picture laid out at its own aspect ratio and each row filled edge to edge with a 1 px seam, no cropping and no gaps. Folders and documents keep their icon plus one line of name; photos stay unlabelled. While a thumbnail is still decoding you get a pale mountain-and-sun placeholder instead of the blue document icon, so a folder of RAW files won't turn into a wall of blue. Selection is an inner accent stroke; the view stays put when the width changes
- **Minimum window size fixed**: the borderless window could be dragged down to a 250×270 box; it now stops at 900×460 (scaled by DPI)
- A fifth palette, "cherry blossom": pale pink with soft purple accents; the palette switcher is one dot that opens a menu, drawn as three diagonal bands
- More AI metadata: EXIF UserComment in JPEG/TIFF, EXIF and XMP in WebP, NovelAI's nested JSON; A1111's `Civitai resources:` list no longer leaks into the prompt
- The address bar is a breadcrumb; one search field for everything (wildcards and `;` alternation now work globally)
- Final tab styling: rounded top, accent line, soft tinted fill; clicking a tab in another pane takes one click
- The copy-address icon is now two text files; the 100 % hint only shows on images

---

## 1.8.6.1 · 2026-12-12

**中文**

- **地址栏改成面包屑**：路径分成可点的段，点哪一段就跳到那一层；点空白处才切成输入框。复制地址按钮照旧
- **搜索三合一**：标题栏的全局搜索吸收格子内搜索的规则——`*.jpg`、`报告?` 通配符和 `;` / `|` 多条件都能用；格子工具栏上那个放大镜去掉了，不再让人犹豫该点哪个
- 修复：最大化窗口里点搜索框，窗口会还原成小窗（标题栏把它当成了拖动）
- 修复：从一个格子点另一个格子的标签，要点两次才生效（切格子时标签按钮被重建，第一下点击落空）
- 图标：刷新换成系统标准字形（原来自己拼的弧线箭头方向是反的）；复制当前地址改成前后两个文件夹；预览图视图改成「一张图」（方框里有山和太阳）
- **激活标签**：顶部橙线 + 整块淡色底 + 圆角，不再是一道孤零零的上边框
- **新增「樱粉」配色**：淡粉底 + 柔紫强调，界面配色从四套变五套；配色入口收成一个圆点，点开才展开
- **AI 图信息**：JPEG / TIFF 的 EXIF UserComment、WebP 的 EXIF 与 XMP、NovelAI 的双层 JSON 都能读了（以前只认 PNG 文本块）；A1111 的 `Civitai resources:` 资源清单不再混进提示词

**English**

- **The address bar is now a breadcrumb**: the path is split into clickable segments — click one to jump to that level, click empty space to switch to an edit box. The copy-address button is unchanged
- **One search instead of two**: the global search in the title bar now takes the in-pane rules — `*.jpg`, `?` wildcards and `;` / `|` for multiple conditions; the magnifier on the pane toolbar is gone so there is no longer a choice to make
- Fixed: clicking the search box in a maximised window shrank the window back (the title bar treated it as a drag)
- Fixed: clicking a tab in another pane needed two clicks (switching panes rebuilt the tab buttons, so the first click was lost)
- Icons: refresh uses the system glyph (the hand-drawn arc had its arrow pointing the wrong way); copy-address shows two folders; the tile view shows a picture (frame with a mountain and a sun)
- **The active tab**: a top accent line plus a soft tinted fill and rounded corners, instead of a lone top border
- **A fifth palette, "cherry blossom"**: pale pink with soft purple accents; the palette switcher is now one dot that opens a menu
- **AI metadata**: EXIF UserComment in JPEG/TIFF, EXIF and XMP in WebP, and NovelAI's nested JSON all read now (it used to be PNG text chunks only); A1111's `Civitai resources:` list no longer leaks into the prompt

---

## 1.8.6 · 2026-12-11

**中文**

- 标题栏中间加了**全局搜索**：`Ctrl+F` 聚焦，三档范围（当前文件夹 / 含子文件夹 / 整台电脑），结果用宽表格铺在右侧格子区（左边快捷栏照样看得见），带图标、点表头排序、可拖列宽，双击结果让当前格子跳过去并选中它
- 搜索靠一个独立的索引引擎：读 NTFS 的 `$MFT` 建全盘索引（管理员权限约 1 分钟，之后秒开）；普通权限会退回目录遍历，慢一些但同样能用。「含子文件夹」不会为了搜一个子目录去建全盘索引
- 左侧快捷栏改成**磁贴网格**：图标在上、文字在下，图标 24px；侧栏 152 最窄也显示 2 列，拖到最宽 360 显示 4 列；网格里拖动排序按最近项判断，不再插错位置
- 第 4 套主题「**暖麦**」：暖米白底 + 橙黄强调，标题栏右侧多一个色块
- 菜单间距大幅收紧（顶层菜单左右内边距 12 → 5）：法语、德语的菜单名比中文长一倍，之前会把最后一项「界面语言」挤出标题栏，一旦挤没连语言都切不回来；现在七种语言的菜单都完整显示，另外右键标题栏 Logo 也能切语言
- 搜索、暖麦主题、粘贴冲突对话框的文案补齐了七种语言
- 预览栏的尺寸行加上**总像素数**：`1088 × 1928 像素 · 2.1 百万像素`

**English**

- Added a **global search** in the middle of the title bar: `Ctrl+F` focuses it, three scopes (current folder / include subfolders / entire PC), results in a wide table over the pane area only (the shortcut bar stays visible), with icons, click-to-sort headers, draggable columns, and double-click to jump to and select the file in the active pane
- The search is backed by a standalone index engine: it reads the NTFS `$MFT` to index whole drives (about a minute as administrator, instant afterwards); without elevation it falls back to walking directories — slower but functional. "Include subfolders" never builds a full-disk index just to search one subtree
- The shortcut bar is now a **tile grid**: icon on top, name below, 24px icons; two columns at the narrowest 152px, four columns at the widest 360px; drag-to-reorder uses nearest-tile hit testing so tiles no longer land in the wrong slot
- Added a fourth theme, **Warm Wheat**: warm off-white with an amber accent, with its own swatch in the title bar
- Tightened the menu spacing considerably (top-level menu padding 12 → 5): French and German menu names are twice as long as Chinese, and the last item ("Language") used to be pushed out of the title bar — once gone there was no way back. All seven languages now fit, and right-clicking the title-bar logo also opens the language menu
- Translated the search UI, the new theme and the paste-conflict dialog into all seven languages
- The preview panel's size row now shows the **megapixel count**: `1088 × 1928 px · 2.1 MP`

---

## 1.8.5.1 · 2026-12-05

**中文**

- 修好「在 QuadCut 里双击 exe，整个界面卡死」：交给系统启动程序的动作挪到后台线程，目标要过 SmartScreen / 杀软扫描、或者自身启动很慢时，界面不再跟着一起卡住（资源管理器之所以没事，是因为它把启动交给自己的后台线程）
- 从别的目录拷来的文件，粘贴时遇到同名会先问一句：**重命名**（默认，新来的存成「名字 副本1」）还是 **替换**（用新的覆盖旧的）；选取消就不粘
- 同一目录里复制再粘贴不打扰，直接生成「名字 副本1」「名字 副本2」；命名格式从原来的「副本」「副本 2」统一成带序号的「副本1」「副本2」，目录名带点（如 `v1.2`）也不会再把 `.2` 当成扩展名

**English**

- Fixed QuadCut freezing entirely when you double-click an exe inside it: handing the file to the shell now happens on a background thread, so a target that has to go through SmartScreen / antivirus scanning, or simply takes a while to start, no longer drags the whole UI down with it (Explorer stays responsive because it hands the launch to its own background thread)
- Pasting a file that already exists under the same name — coming from another folder — now asks first: **rename** (the default, the newcomer is saved as "name copy1") or **replace** (overwrite the old one); cancelling skips the paste
- Copying and pasting inside the same folder stays quiet and just produces "name copy1", "name copy2"; the naming is now consistently numbered ("copy1", "copy2") instead of the old "copy" / "copy 2", and folder names containing a dot (like `v1.2`) no longer lose the ".2" as if it were an extension

---

## 1.8.5 · 2026-11-22

**中文**

- 进目录再退回来之后，方向键从**刚离开的那个文件夹**继续往下挪（以前会跳回第一项；删完东西再退回来时更明显）
- 方向键挪到列表最后一项不会再把焦点甩到别的格子里
- 删除加了进度卡片：显示当前删的是哪个文件（`文件名 (i/N)`）和百分比，可以中途取消；删完选中仍落在补位的那一项
- 修好删空文件夹时弹「没有找到项目」并卡三秒的问题
- 详细列表和小图标视图里，`exe` / `ico` / `msi` 这些显示**自己的**图标（以前一律是通用蓝白窗口）；大安装包首次读取较慢，之后走磁盘缓存秒出，重启程序也不用再等
- 把文件夹拖到标签栏或地址栏，就在**拖到的那个格子**里新开一个标签打开它（标签满 6 个时不接）
- 提示词支持「多条提示词框 + 循环按轮次取第 N 条」的工作流（`ttN text7BOX_concat` 这类，字段叫 `text1…textN`），整份提示词都能读出来；预览栏不再截成 173 字，改成固定高度内可滚动、保留换行
- 版本号升到 1.8.5

**English**

- After going into a folder and back out, the arrow keys continue from **the folder you just left** instead of jumping back to the first item (this was most obvious after deleting something and going back up)
- The arrow keys no longer throw focus into another pane when you reach the last item
- Deletion now shows a progress card: the file being deleted (`name (i/N)`) plus a percentage, and it can be cancelled midway; afterwards the selection lands on the item that moved up
- Fixed deleting an empty folder showing a "Item Not Found" error box and hanging for three seconds
- In Details and Small-icons view, `exe` / `ico` / `msi` files now show **their own** icons instead of the generic blue-white window; large installers are slow the first time, then come straight from the on-disk cache, including after a restart
- Drag a folder onto the tab strip or the address bar and it opens in a new tab **in that pane** (not accepted once six tabs are open)
- Prompts from "multiple prompt boxes + loop that takes the Nth one" workflows (`ttN text7BOX_concat` and the like, fields `text1…textN`) are now read in full; the preview panel no longer truncates to 173 characters but scrolls inside a fixed height and keeps line breaks
- Version bumped to 1.8.5

---

## 1.8.4.1 · 2026-11-15

**中文**

- 修好格子里的自定义文件夹图标不显示：详细列表、小图标视图里，给文件夹换过图标（`desktop.ini` 的 `IconResource`）的现在显示那个图标，之前一律是通用黄文件夹；标签和格子共用同一套判定，F5 刷新后立刻生效
- 修好磁贴 / 中等图标视图里长文件名被竖着切掉半行：名称区域加高，完整显示三行，再长才以省略号收尾
- 版本号改为 1.8.4.1（关于窗口支持四段版本号）

**English**

- Fixed custom folder icons not showing inside panes: in Details and Small-icons view, folders with a custom icon (`IconResource` in `desktop.ini`) now show it instead of the generic yellow folder. Tabs and panes share the same check, and F5 applies a change immediately
- Fixed long file names being cut in half vertically in Tiles and Medium-icons view: the name area is taller and shows a full three lines, ending with an ellipsis only when longer
- Version is now 1.8.4.1 (the About window handles four-part version numbers)

---

## 1.8.4 · 2026-11-13

**中文**

- 只有一个格子处于激活态：其余格子里当前标签显示为灰色，四格标签不再一起高亮
- 新建标签排在最后，路径取**本格当前激活的那个标签**（视图、排序、预览状态也跟着它）
- 标签图标跟着文件夹走：给文件夹换过图标（`desktop.ini` 里的 `IconResource`）的，标签上直接显示那个图标；没换过的仍然用主题色的小文件夹
- 复制/移动的进度卡片新增「取消」按钮，可以中途停下；已经写进去的半截文件自动删掉
- 小图标视图直接显示缩略图，不用先切到缩略图再切回来；只对有缩略图的类型批量取图
- 详细列表的列顺序改为 名称 / 大小 / 修改日期 / 类型，去掉那个没有意义的空占位列
- 放大某一格后，被压小的格子合并成**同一条**竖条，压几个就在条内纵向分几块（原来是并排几条细竖条）
- 修 AI 提示词读错：提示词优化 / 翻译类节点（✨提示词优化 等）原来显示的是它加工后的英文译文，现在优先取人写的原文；纯展示节点（easy showAnything 等）的缓存文本不再被当成提示词
- 内存占用大改：全尺寸图缓存从「每格 4 张」改成全程共用一份、按字节封顶；原图预解码从「选中就解」改成停住 400ms 才解、全局串行、换选中立刻取消；缩略图缓存从「满 4000 条清空」改成按字节淘汰；预览栏取图从 520 DIP 降到 300 DIP（显示区只有 268 DIP，肉眼看不出差别）；16 位 PNG 不再按 8 字节/像素解码
- 实测（60 张 6000×4000 照片，四格分别翻 25 / 10 / 10 / 10 张）：峰值从 1052 MB 降到 476 MB，稳定占用从 775 MB 降到 390 MB
- 发布包改名带上版本与架构：`QuadCut-1.8.4-win-x64.exe` / `-portable.zip` / `-lite.zip`，32 位系统的用户一眼就知道下不了，不用白下 70 MB
- 配置文件解析失败时先留一份 `config.broken-时间戳.json` 再重置，不再静默覆盖掉用户那份
- 版本号升到 1.8.4

**English**

- Only one pane is active now: in the other panes the current tab turns grey, instead of every tab strip lighting up at once
- New tabs are appended at the end and take the path of the **currently active tab** in that pane (view, sorting and preview state follow it too)
- Tab icons follow the folder: if a folder has a custom icon (`IconResource` in `desktop.ini`), the tab shows that icon; folders without one keep the small theme-coloured folder
- The copy/move progress card has a Cancel button: a transfer can be stopped midway and the partially written file is removed
- Small-icon view shows thumbnails right away, no need to switch to thumbnail view and back; images are fetched in a batch, only for types that have thumbnails
- Details view column order is now Name / Size / Date modified / Type, and the meaningless empty placeholder column is gone
- When one pane is maximized, the compressed panes now share a **single** vertical strip, split into one block per pane (previously they were several thin side-by-side strips)
- Fixed wrong AI prompts: prompt expander / translator nodes (✨ Prompt Optimize and the like) used to show their translated English output; now the original text you typed is preferred, and cached text from display-only nodes (easy showAnything etc.) is no longer taken as the prompt
- Memory rework: the full-size image cache is now one shared pool with a byte budget instead of 4 images per pane; pre-decoding waits 400 ms and runs one at a time globally, cancelled as soon as the selection changes; the thumbnail cache evicts by bytes instead of "clear at 4000 entries"; preview thumbnails are fetched at 300 DIP instead of 520 (the visible area is only 268 DIP, so no difference to the eye); 16-bit PNGs are no longer decoded at 8 bytes per pixel
- Measured (60 photos of 6000×4000, arrowing 25 / 10 / 10 / 10 through four panes): peak down from 1052 MB to 476 MB, steady state down from 775 MB to 390 MB
- Release assets now carry version and architecture: `QuadCut-1.8.4-win-x64.exe` / `-portable.zip` / `-lite.zip`, so 32-bit users can tell at a glance and do not waste a 70 MB download
- When the config file fails to parse, a `config.broken-<timestamp>.json` copy is kept before resetting, instead of silently overwriting the user's settings
- Version bumped to 1.8.4

---

## 1.8.3 · 2026-11-07

**中文**

- 修好部分 PNG 的 AI 图读不出参数：ComfyUI 的 tEXt / zTXt / iTXt 文本块全部读取，prompt 里的 `NaN` / `Infinity` 不再让整份解析失败，没有采样器的工作流回退到 workflow 节点
- 支持 A1111 的 `parameters` 文本块
- 格子右上角小圆点放大 / 还原，其余格子收成图标竖条；修好拖动分隔条后缩放窗口露出黑区的问题
- README 出七种语言版本（简体 / 繁體 / 英 / 日 / 韩 / 法 / 德），标题与「致敬 Q-Dir」使用金色 SVG

**English**

- Fixed AI parameters failing to read on some PNG files: all ComfyUI tEXt / zTXt / iTXt chunks are read, `NaN` / `Infinity` inside the prompt no longer break parsing, and workflows without a sampler fall back to the workflow node
- Added support for the A1111 `parameters` text block
- The dot at a pane's top-right corner maximizes / restores it and squeezes the other panes into icon strips; fixed black areas appearing when resizing the window after dragging a splitter
- README published in seven languages (Simplified Chinese, Traditional Chinese, English, Japanese, Korean, French, German), with gold SVG headings

---

## 1.8.2 · 2026-11-07

**中文**

- 方向键续选、TXT / PDF / PPTX 预览、切回窗口自动刷新
- 删除后选中落在补位上来的那一项；同目录粘贴生成「副本」
- 快捷栏可以整条贴到窗口右侧
- 状态栏显示当前磁盘剩余空间
- 快捷方式去掉 `.lnk` 后缀与系统箭头；100% 查看原图定名「焦点快查」

**English**

- Arrow-key continued selection, TXT / PDF / PPTX previews, auto-refresh when switching back to the window
- After a delete, selection lands on the item that slid up into place; pasting in the same folder creates a "copy"
- The shortcut bar can be docked to the right edge of the window
- Status bar shows the free space of the current drive
- Shortcuts drop the `.lnk` extension and get the system arrow; the 100% view is named "Quick focus check"
