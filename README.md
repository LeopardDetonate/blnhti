> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# 🪞 推妖镜 BotZapper

> One flash of the demon mirror and the monsters show themselves; one click from you and the world goes quiet.

Spots junk accounts in X (Twitter) reply threads — porn funnels, phishing, part-time task scams, financial fraud — highlights them in yellow, and gives you **one-click native blocking** in a Chrome extension.

![License](https://img.shields.io/badge/license-MIT-green) ![Chrome MV3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285G4?logo=googlechrome&logoColor=white) ![零依赖](https://img.shields.io/badge/dependencies-0-success) ![测试](https://img.shields.io/badge/tests-58%2F58%20passing-brightgreen) ![隐私](https://img.shields.io/badge/privacy-no%20telemetry-blue)

![推妖镜效果演示](docs/screenshot-timeline.png)

*The demo page is the mock page bundled in the repo (`test/fixture.html`); it shows the yellow boxes, the demon score, the reasons for each hit, and the block / not-a-match buttons.*

## Why it's needed

Scroll through an X reply thread and nine out of ten "girls" are shills: porn funnels, gambling phishing, part-time task scams, romance-scam scripts — and they dodge keyword filters with full-width letters, emoji spacing, traditional characters, and pinyin homophones (`vx`, `薇信`). The platform doesn't police it, and reporting and blocking by hand is slow and exhausting.

推妖镜 does exactly one thing: **mark the monsters so you can take them out yourself.** Detection runs entirely in your browser, and blocking goes through X's official endpoint using your own logged-in session — so it takes effect server-side and syncs across all your devices. It's not a front-end illusion that just hides things from your eyes.

## Features

### 🔍 Detection: a scoring engine built to beat disguises

- **Local scoring engine**: weighted sum of dictionary hits; only a total above the threshold gets highlighted. 116 built-in rules (85 text + 5 regex + 26 nickname), **fully open and verifiable**, with **zero network requests** during detection.
- **Every character disguise seen through**: full-width letters (`ｖｘ`), zero-width characters, emoji spacing (`看.我.主.页`, `不进入生活🙅只进入身体`), **traditional character variants** (`約炮` → `约炮`, folded automatically by the normalization layer), **pinyin homophones** (`vx`, `+v`, `薇信`, `薇芯`, `威芯`) — all still surface.
- **Same-page repeat detection**: multiple accounts repeating the same text on one page (≥3 times, ≥8 characters) is judged machine spam and fed into the score as a combined signal.
- **Three-tier dictionary merge**: custom words > remote hot-updated words > built-in words; identical forms override rather than double-count.
- **Hot rule updates**: point it at a remote rules JSON URL (GitHub Raw / jsDelivr) and it syncs daily to keep up with new spam variants. The remote dictionary accepts plain-text terms only (no regex, to prevent injection) and its structure is validated. See [rules/remote-rules.json](rules/remote-rules.json).
- **Rule sandbox**: paste any comment into the popup to see the demon score and hit breakdown live (which word, what weight, matched in the body or the nickname), and simulate the same-page repeat signal — tuning the dictionary no longer means bouncing back to X and retrying.

### ⚡ Catching monsters: one-click native blocking

- **Yellow highlighting**: a yellow box around matching comments, plus the demon score and the reasons for the hit (e.g. "profile funnel, porn traffic, same-page repeat").
- **Single block / one-tap cleanup**: a red "Block" button inside each yellow box; the badge in the bottom-left shows "N monsters on this page" and can clean the whole page at once.
- **Native blocking**: calls X's official block endpoint — effective server-side, synced across all devices.
- **Undo**: a "Recently blocked" list in the popup undoes a mistaken block with one click (it goes through the same rate-limited queue and doesn't use up the daily quota).

### 🛡️ Anti-flagging: slow is smooth

- All block requests run through a browser-wide **serial queue**, with a random 800–2000ms delay between adjacent requests;
- HTTP 429 **trips the breaker immediately**, followed by a silent 10-minute cooldown and automatic recovery;
- **Daily cap** of 50 by default (adjustable in the popup); it stops when the cap is reached, so a slip of the hand can't trigger risk controls;
- Transient network failures retry up to 3 times; if the browser restarts midway, the queue is restored from disk — no lost tasks, no duplicate requests.

### ❤️ No friendly fire: better to miss two than to hit one wrong

- The currently logged-in user is always exempt — you never get boxed yourself;
- Every yellow box has a prominent "Not a match" button: one click restores normal display and puts the account on a **permanent allowlist** (manageable from the popup);
- Three sensitivity levels — lenient / standard / strict (the default standard highlights only on a single strong signal or a pair of medium signals; a single medium signal never triggers).

### 🔒 Privacy: nothing collected

No remote reporting, no analytics, no accounts — all data stays in your browser. The only permissions are `storage`, `alarms`, and the x.com domain (explained one by one below).

## Install (developer mode)

1. Download or clone this repository;
2. Open Chrome and go to `chrome://extensions`;
3. Turn on "Developer mode" in the top-right corner;
4. Click "Load unpacked" and select the repository root (the folder containing `manifest.json`);
5. Reload x.com — once the "🪞 推妖镜" badge shows in the bottom-left, you're set.

## Usage

- Suspicious comments get a yellow box; click the red "Block" inside it to natively block that account through the official endpoint;
- The bottom-left badge shows how many were caught on the current page; click "Clean all" to block every monster on the page in one batch;
- Click "Not a match": the comment returns to normal immediately and the account goes on the permanent allowlist;
- To add your own banned words: click the 推妖镜 icon in the toolbar → "Custom banned words" → enter the word, choose a weight (strong = flags on its own / medium = needs a combination / weak = adds weight) → Add, effective immediately;
- To check how a word performs: paste text into the popup's "Rule sandbox" and watch the score and hit breakdown update live;
- The popup also has: master switch, sensitivity, today's quota (progress bar), total monsters caught, allowlist management, queue status, and undo for recent blocks.

## How does it call the block endpoint?

Block requests are sent by the extension's service worker **from your browser, using your own logged-in session** — semantically identical to you clicking the "Block" button on the page yourself. The extension just saves you the four steps of "three-dot menu → Block → Confirm". It applies
### v0.2.0
- 同页复读检测、撤销拉黑、规则热更新(远程词库)、自定义违规词(默认「强」)、每日限额可调;
- 上下文失效静默降级:扩展重载后旧页签不再报错。

### v0.1.0
- MVP:本地识别、黄框标注、串行限速原生拉黑、三层白名单、误判豁免。

## 开发

零依赖、无构建步骤,纯 Manifest V3 原生 JS。

```
node --test "tests/*.test.mjs"   # 单元测试(58 例:识别引擎、归一化与队列决策)
python3 scripts/gen-icons.py     # 重新生成图标(需 Pillow)
```

打开 `test/fixture.html`(模拟 X DOM + chrome API mock)可在不登录 X 的情况下调试识别与 UI 全流程;`test/fixture.html?autoblock=1` 自动演示拉黑状态流转,`?clobber=1` 模拟 React 重渲染覆写样式的回归场景。

```
src/
├── core/          # 纯函数核心(浏览器/Node 共用,单测覆盖)
│   ├── normalize.js   # 全角/零宽/emoji/插空/繁简归一化
│   ├── rules.js       # 内置词库 + 远程词库校验(全文公开)
│   ├── detector.js    # 评分引擎(内置词 + 远程词 + 自定义词合并)
│   ├── queue-policy.js # 拉黑队列决策(熔断/限额/恢复,纯函数)
│   ├── auth.js        # 会话凭据与响应映射
│   └── storage.js     # chrome.storage 封装
├── content/       # 内容脚本
│   ├── ui.js          # 高亮/按钮/浮动徽章
│   └── main.js        # DOM 监听、复读聚类、指纹短路缓存
├── background/    # service worker:串行拉黑/撤销队列 + 规则热更新
└── popup/         # 设置面板 + 规则试算器
rules/
└── remote-rules.json  # 远程词库发布源(推到 GitHub 后在弹窗里填地址启用热更新)
```

## 免责声明

本项目与 X/Twitter 无任何关联。识别结果仅为启发式提示,拉黑动作由用户手动确认执行。请理性治理评论区,尊重其他用户。

---

MIT License


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
