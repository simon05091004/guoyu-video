# 耶誕節 字音字形大挑戰 · Sounds & Shapes Quiz

六上第十課〈耶誕節〉的字音字形教材：先投影抄寫簡報讓學生抄進作業簿，抄完再用平板掃 QR code 玩搶答遊戲。
內容依老師提供的〈第十課 字音字形〉簡報（七組重點字）整理，玩法和第八、九課一樣。

- **投影頁（老師）**：[`host.html`](host.html) — QR code、房號、選關與即時排行榜
- **遊戲（學生）**：[`index.html`](index.html) — 平板掃碼後開啟的頁面
- **抄寫簡報**：[`耶誕節字音字形.pptx`](耶誕節字音字形.pptx)

線上版（GitHub Pages）：

```
https://simon05091004.github.io/guoyu-video/christmas/host.html   ← 投影這一頁
https://simon05091004.github.io/guoyu-video/christmas/            ← 學生玩的頁面
```

## 抄寫簡報

11 張：封面（七組字一覽）、抄寫方法、①～⑦ 每組一張（田字格大字標楷體、注音、部首、語詞、「訣」說明怎麼分辨）、
抄完再檢查（六個最容易錯的地方）、上場挑戰（按鈕直接開啟遊戲投影頁）。每張都有講者備忘稿。

## 內容

31 題，八關。第一到第七關對照七組字，第八關綜合挑戰：

| 關卡 | 字組 | 讀音 | 題數 |
| --- | --- | --- | --- |
| 一 | 耶・邪 | 耶 ㄧㄝˊ；邪 ㄒㄧㄝˊ | 3 |
| 二 | 郊・效 | 郊 ㄐㄧㄠ；效 ㄒㄧㄠˋ | 3 |
| 三 | 祥・詳・洋・徉・烊 | 祥、詳 ㄒㄧㄤˊ；洋、徉、烊 ㄧㄤˊ | 4 |
| 四 | 劈・壁・臂・璧 | 劈 ㄆㄧ；壁、臂、璧 ㄅㄧˋ | 4 |
| 五 | 辯・辨・辮・辦・瓣 | 辯、辨、辮 ㄅㄧㄢˋ；辦、瓣 ㄅㄢˋ | 5 |
| 六 | 貧・貪 | 貧 ㄆㄧㄣˊ；貪 ㄊㄢ | 3 |
| 七 | 稍・梢・俏・消・銷 | 稍、梢 ㄕㄠ；俏 ㄑㄧㄠˋ；消、銷 ㄒㄧㄠ | 4 |
| 八 | 綜合挑戰 | 找錯字（辨公、消售、貪窮、完壁歸趙）、比讀音 | 5 |

原簡報「隨堂練習」的八個填空句（郊外踏青、效果、慈祥、詳細、辮子、辦公、貪心不足、樹梢）都放進了遊戲，
課堂上練過的句子，遊戲裡會再遇到一次。

## 即時全班排行榜

和其他課的遊戲共用同一個 Firebase 專案（[`firebase-config.js`](firebase-config.js) 已填好），
房號各自隨機產生；平板上的成績用 `xm10.` 開頭的 localStorage，和其他課分開。
設定與安全說明見 [`../bubble-tea/README.md`](../bubble-tea/README.md)。

## 要改題目？

內容的來源是 [`lesson.json`](lesson.json)，用 `zi-yin-zi-xing` skill 的兩支腳本重新產生：

```bash
python3 <skill>/scripts/build_game.py christmas/lesson.json christmas --force
NODE_PATH=<pptxgenjs 所在的 node_modules> node <skill>/scripts/build_deck.js christmas/lesson.json christmas/耶誕節字音字形.pptx
```

也可以直接改 [`index.html`](index.html) 的「課程內容」區塊或在 PowerPoint 裡改簡報——但之後重跑腳本會蓋掉直接改的地方，
所以兩種方式擇一就好。
