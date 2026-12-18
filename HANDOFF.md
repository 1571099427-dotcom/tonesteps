# ToneSteps 音阶工坊 · Antigravity 交接

在包含本文、`demo/`、`docs/` 和 `.git/` 的根目录打开项目。代码基线为 [51ecdcf](https://github.com/1571099427-dotcom/tonesteps/commit/51ecdcf)。后续接手时先用 `git status -sb` 和 `git log -1 --oneline` 核对工作区，保留团队尚未提交的修改。

## 用一分钟跑通项目

1. 直接用浏览器打开 [demo/index.html](demo/index.html)，等播放键可用后点播放。原型由 HTML、CSS、原生 JavaScript 和 Web Audio 构成，单文件运行，无需安装依赖或构建。
2. 如果打开的是旧存档，在右上角「…」选「载入夜航」。这一步可撤销。点「保存」会写入当前浏览器的作品槽，测试时请用独立浏览器配置，避免覆盖用户作品。
3. 点主旋律第 2 小节，确认显示 G13。点「升一级」试听，再撤销。点「音色」调整包络，听下一轮。手机点「编曲」返回，桌面直接看左侧时间线。
4. 需要测试公开版时，在项目根目录运行下面的命令，访问 [本地预览](http://127.0.0.1:8173/)。结束后按 Ctrl+C。

```powershell
python -m http.server 8173 --bind 127.0.0.1 --directory demo
```

**两种打开方式听起来会有区别。** 仅 `file:` 路径会尝试加载同目录的私人音源。HTTP 预览使用内置合成器和打击乐，适合测界面和公开版兼容性。新克隆的仓库也只有内置音色。两种入口的浏览器存档可能不同。

## 产品取舍

目标是让编曲新手在微信里随手改出一段循环，听懂旋律、节奏、和声与音色之间的关系。当前交付物是浏览器 Demo，微信小程序工程与真机验证尚未完成。

- **先听再改。** 给每轨提供预设和推荐搭配。引导创作固定乐器职责，自由创作逐步开放控制。混音尽量自动处理。允许试听和撤销，避免每次遇到紧张音程就拦截创作。
- **一轨一条时间线。** 小节是编辑选区。当前支持单小节复制、粘贴和向后重复。后续可扩展连续多小节选区，保留直接点片段编辑的方式。代码里的 `patterns` 是各轨预设编号，无需让初学者先建立 Pattern。
- **和声要解释实际作用。** 先显示当前调式下的和弦名，再解释共同音、倾向和解决。比如《夜航》从 Dm9 到 G13，键盘保留 F、A、E，C 下行半音到 B。改变级数时让跟随中的键盘与贝斯联动。
- **音色靠听感教学。** 保留波形、ADSR、滤波、LFO 可视化，以及压缩、失真、混响的单旋钮和旁通。区分采样轨、转场 FX 轨和音色页的效果器。
- **音乐方向。** 当前示例《夜航》是 122 BPM、D Dorian、57% 十六分摇摆的 Funky House。保留切分、轻重音和插空应答。用户喜欢有力度的 House，避开极端硬核电子乐。旧示例已移除。

## 界面交接

先读[视觉与交互规范](docs/interface.md)，对照[手机编曲](docs/mobile.jpg)、[手机旋律](docs/melody.jpg)和[桌面双栏](docs/desktop.jpg)。当前方向是 iOS 浅色分组，玫红标识播放和选中状态，轨道颜色区分声部。用户尤其在意操作成本，后续评审优先看完成一次修改需要多少次点击和滚动。当前设计仍可迭代。

宽度不超过 960 CSS 像素时，编曲与编辑分屏，底部常驻播放条。宽屏下左侧编曲、右侧编辑。点小节编号定位播放，点片段进入编辑。播放位置和编辑选区可以不同。工程设置、载入、新建和 MIDI 导出集中在「…」里。

## 代码导航

下表的函数都在 [demo/index.html](demo/index.html) 中，可直接搜索名称。

| 要改什么 | 从哪里看 | 容易出错的地方 |
| --- | --- | --- |
| 初始工程和存档 | `ferryProject`、`blankProject`、`storage`、`importsKey` | 默认八小节，兼容旧四小节。按 `song.lead.length` 遍历 |
| UI 与操作 | `draw`、`drawBoard`、`openEditor`、`showTrack`、`seek` | 面板会重新生成，留意滚动位置、焦点和监听器 |
| 五个编辑工具 | `drawChords`、`drawPresets`、`drawMelody`、`drawTone`、`drawSamples` | 当前音轨、编辑小节和工具由 `track`、`bar`、`tab` 表示 |
| 和声与音符 | `pitch`、`chord`、`harmony`、`keyboardNotes`、`events` | 级数从 0 开始。新旋律每小节 16 格，播放事件的 step 与 duration 以八分音符为单位 |
| 复制与撤销 | `copyData`、`pasteAt`、`change`、`snapshot` | 伴奏粘贴后写入 `song.overrides`，标 ◆ 的片段保持独立。批量编辑应一次撤销 |
| 音频与时间 | `initAudio`、`syncAudio`、`tick`、`swungStep`、`voice`、`playSample` | 从用户手势启动音频。改节奏后同时验证循环边界和 MIDI |
| 音源与导出 | `installLocalSounds`、`importSample`、`projectMidi` | MIDI Type 1，480 PPQ。采样和 FX 只导出触发音符 |

轨道索引依次为 0 主旋律、1 键盘、2 贝斯、3 鼓组、4 采样、5 FX、6 切分吉他。只有 4、5 使用 `song.hits`。新增轨道时一起检查音色、混音、静音、事件、旧存档和 MIDI 映射。

## 文件与数据边界

- 公开仓库 [1571099427-dotcom/tonesteps](https://github.com/1571099427-dotcom/tonesteps) 当前使用 `main`。提交前查看 `git diff --cached --stat` 和 `git diff --cached --check`。按团队安排同步远端。
- 私人音源 `demo/local-pack.js` 和 `demo/local-serum.js` 及试听 `demo/Night-Ferry*.wav` 已被忽略。保留原件，不强制加入 Git，也不要把采样数据内嵌到公开 HTML。Serum 音色是多音高录音，浏览器没有直接运行插件。
- [主段 MIDI](demo/Night-Ferry-Hook.mid) 对应八小节示例。[完整版 MIDI](demo/Night-Ferry-122.mid) 有引子、间奏、再现和收尾。Demo 运行时从代码生成音符，单独替换 MIDI 文件不会改变网页播放内容。
- `localStorage` 中 `tonesteps-demo-v1` 保存作品，`tonesteps-imports-v1` 保存用户导入的短采样。修改结构时保留兼容读取，避免清空存档。

## 下一轮建议与回归检查

先根据用户最新反馈决定任务。下列建议尚未排期。

1. 在真实手机上观察初次使用者完成「选片段 → 改音符 → 听对比 → 撤销」的过程，检查 M/S、钢琴格和横向滚动是否容易误触，检查底部安全区。
2. 补齐连续小节选区和自由创作能力。当前固定七轨，两个模式的差异仍有限。模板、动态增删轨、长工程、音频导出等规划见[产品文档](docs/product.md)。教学文案见[音乐知识库](docs/music-knowledge.md)。
3. 迁移微信前单独验证多轨调度、音源体积、存储和中断恢复。保留浏览器版作为听感与交互参照。

仓库暂未附带自动化测试脚本。改动后至少手测手机窄屏与桌面双栏，切换五个工具，确认播放、停止、单节循环、静音和独奏。验证和弦试听不改工程，套用后可撤销，粘贴的独立伴奏不会被和弦改写。再用测试存档刷新重开，导出 MIDI，并分别验证有无本机音源时都能播放。
