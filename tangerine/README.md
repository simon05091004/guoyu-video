# 橘子 字音字形大挑戰 · Sounds & Shapes Quiz

六上第十二課〈橘子〉的字音字形教材：先投影抄寫簡報讓學生抄進作業簿，抄完再用平板掃 QR code 玩搶答遊戲。
題目照課本「字音字形」的十一組字出，玩法和第八～十一課一樣。

- **投影頁（老師）**：[`host.html`](host.html) — QR code、房號、選關與即時排行榜
- **遊戲（學生）**：[`index.html`](index.html) — 平板掃碼後開啟的頁面
- **抄寫簡報**：[`橘子字音字形.pptx`](橘子字音字形.pptx)

線上版（GitHub Pages）：

```
https://simon05091004.github.io/guoyu-video/tangerine/host.html   ← 投影這一頁
https://simon05091004.github.io/guoyu-video/tangerine/            ← 學生玩的頁面
```

## 抄寫簡報

15 張：封面（十一組字一覽）、抄寫方法、①～⑪ 每組一張（田字格大字標楷體、注音、部首、語詞、「訣」說明怎麼分辨）、
抄完再檢查（六個最容易錯的地方）、上場挑戰（按鈕直接開啟遊戲投影頁）。每張都有講者備忘稿。

## 內容

39 題，十二關。第一到第十一關對照課本的 ①～⑪，第十二關綜合挑戰：

| 關卡 | 字組 | 讀音 | 題數 |
| --- | --- | --- | --- |
| 一 | 廂・相 | 都唸 ㄒㄧㄤ | 3 |
| 二 | 淒・棲 | 都唸 ㄑㄧ | 3 |
| 三 | 隧・遂・燧 | 都唸 ㄙㄨㄟˋ | 3 |
| 四 | 卯・卵 | 卯 ㄇㄠˇ；卵 ㄌㄨㄢˇ | 3 |
| 五 | 貫・慣 | 都唸 ㄍㄨㄢˋ | 3 |
| 六 | 岔・盆 | 岔 ㄔㄚˋ；盆 ㄆㄣˊ | 3 |
| 七 | 欄・攔・瀾・爛 | 欄、攔、瀾 ㄌㄢˊ；爛 ㄌㄢˋ | 4 |
| 八 | 柵・刪・珊 | 柵 ㄓㄚˋ；刪、珊 ㄕㄢ | 3 |
| 九 | 陰・蔭 | 陰 ㄧㄣ；蔭 ㄧㄣˋ | 3 |
| 十 | 扔・仍 | 扔 ㄖㄥ；仍 ㄖㄥˊ | 3 |
| 十一 | 悶 | ㄇㄣˋ（鬱悶、苦悶）／ㄇㄣ（悶熱、悶雷） | 3 |
| 十二 | 綜合挑戰 | 找錯字（全神慣注、產卯、燦欄、珊除）、比讀音 | 5 |

## 即時全班排行榜

和其他課的遊戲共用同一個 Firebase 專案（[`firebase-config.js`](firebase-config.js) 已填好），
房號各自隨機產生；平板上的成績用 `tg12.` 開頭的 localStorage，和其他課分開。
設定與安全說明見 [`../bubble-tea/README.md`](../bubble-tea/README.md)。

## 要改題目？

內容的來源是 [`lesson.json`](lesson.json)，用 `zi-yin-zi-xing` skill 的兩支腳本重新產生：

```bash
python3 <skill>/scripts/build_game.py tangerine/lesson.json tangerine --force
NODE_PATH=<pptxgenjs 所在的 node_modules> node <skill>/scripts/build_deck.js tangerine/lesson.json tangerine/橘子字音字形.pptx
```

也可以直接改 [`index.html`](index.html) 的「課程內容」區塊或在 PowerPoint 裡改簡報——但之後重跑腳本會蓋掉直接改的地方，
所以兩種方式擇一就好。
