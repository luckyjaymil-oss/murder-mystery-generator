# 剧本杀生成器 · 万圣夜谋杀谜案 (Murder-Mystery Generator)

> Type one sentence, get a full playable murder mystery — characters, murderer, tarot clues and a six-act storyboard; friends join by code or QR.

A Halloween murder-mystery game generator built in Kiro (Frankenstein). Type one sentence and it generates a complete playable mystery: 5–6 characters, the murderer, tarot-style clue spreads, and a six-act canvas storyboard, ending with an accusation round and a truth recap. Each game issues a 6-digit invite code and a QR code so friends can join the same game by typing the code or scanning. Built with Kiro; tarot spreads and storyboard build on two earlier prototypes (tarot app, canvas director platform).

- **Built with:** Kiro, HTML/CSS/JS
- **Category:** Frankenstein (Kiroween 2026)

## 玩法

1. 输入一句话（例如“万圣夜，古堡里死了一位魔术师”），点生成。
2. 得到一整局游戏：5–6 个角色（含凶手与各自的动机、秘密剧本）、10 张塔罗牌线索（其中 3 条关键线索可唯一锁定凶手）、六幕故事板。
3. 和朋友一起推理：每局生成一个 6 位邀请码和二维码，朋友输码或扫码即可加入同一局。
4. 公开指认凶手后，真相时间线复盘会还原整个案件，并给出侦探评分。

## 本地运行

静态单页应用，无需构建、无需后端：

```bash
# 直接用浏览器打开 index.html 即可，或起一个本地服务：
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 目录结构

```
.
├── index.html                  # 游戏本体（静态单页）
├── assets/
│   └── mansion.webp            # 古堡主视觉
├── .kiro/
│   ├── steering/product.md     # 产品说明（Kiro steering）
│   └── specs/murder-mystery-generator/requirements.md  # 需求规格
└── README.md
```

## 说明

- 本项目为 Kiroween 2026 参赛作品，使用 Kiro 开发。
- 生成内容由确定性算法驱动：同一邀请码对应同一局游戏，方便朋友复现与对局。
