# 空城計 字音字形大挑戰 · Sounds & Shapes Quiz

六上第九課〈空城計〉的字音字形教材：先投影抄寫簡報讓學生抄進作業簿，抄完再用平板掃 QR code 玩搶答遊戲。
題目照課本「字音字形」的十組字出，玩法和第八課〈狐假虎威〉一樣。

- **投影頁（老師）**：[`host.html`](host.html) — QR code、房號、選關與即時排行榜
- **遊戲（學生）**：[`index.html`](index.html) — 平板掃碼後開啟的頁面
- **抄寫簡報**：[`空城計字音字形.pptx`](空城計字音字形.pptx)

線上版（GitHub Pages）：

```
https://simon05091004.github.io/guoyu-video/empty-city/host.html   ← 投影這一頁
https://simon05091004.github.io/guoyu-video/empty-city/            ← 學生玩的頁面
```

## 抄寫簡報

14 張：封面（十組字一覽）、抄寫方法、①～⑩ 每組一張（田字格大字標楷體、注音、部首、語詞、「訣」說明怎麼分辨）、
抄完再檢查（六個最容易錯的地方）、上場挑戰（按鈕直接開啟遊戲投影頁）。每張都有講者備忘稿。

## 內容

37 題，十一關。第一到第十關對照課本的 ①～⑩，第十一關把十組字混在一起考：

| 關卡 | 字組 | 讀音 | 題數 |
| --- | --- | --- | --- |
| 一 | 旗・期・欺・棋 | 旗、期、棋 ㄑㄧˊ；欺 ㄑㄧ | 3 |
| 二 | 幟・識・織 | 幟 ㄓˋ；識 ㄕˋ；織 ㄓ | 3 |
| 三 | 崗・綱・剛 | 崗 ㄍㄤˇ；綱、剛 ㄍㄤ | 3 |
| 四 | 崗 | ㄍㄤˇ（崗位、站崗）／ㄍㄤ（山崗、花崗石） | 3 |
| 五 | 姓・性 | 都唸 ㄒㄧㄥˋ（百姓、貴姓／個性、性情） | 3 |
| 六 | 倘・淌・徜・躺・趟 | 倘、淌、躺 ㄊㄤˇ；徜 ㄔㄤˊ；趟 ㄊㄤˋ | 4 |
| 七 | 僮・撞・憧・幢 | 僮 ㄊㄨㄥˊ；撞 ㄓㄨㄤˋ；憧 ㄔㄨㄥ；幢 ㄔㄨㄤˊ | 4 |
| 八 | 撤・撒 | 撤 ㄔㄜˋ；撒 ㄙㄚˇ（撒落）／ㄙㄚ（撒嬌、撒謊） | 3 |
| 九 | 諸・緒 | 諸 ㄓㄨ；緒 ㄒㄩˋ | 3 |
| 十 | 丞・承 | 都唸 ㄔㄥˊ（丞相／承認、承擔） | 3 |
| 十一 | 綜合挑戰 | 找錯字、比讀音 | 5 |

題型：看注音選國字、看國字選注音、配對、是非、找錯字。答案選項用大字楷書。
有幾題連到課文情節：諸葛亮藏起旗幟、士兵守住崗位、扮成百姓掃街、城樓上彈琴身邊有書僮、
司馬懿心想「倘若有埋伏」而撤退、諸葛亮是蜀國的丞相。

## 即時全班排行榜

和 `../bubble-tea/`、`../fox-tiger/` 共用同一個 Firebase 專案（[`firebase-config.js`](firebase-config.js) 已填好），
房號各自隨機產生；平板上的成績用 `ec9.` 開頭的 localStorage，和其他課分開。
設定與安全說明見 [`../bubble-tea/README.md`](../bubble-tea/README.md)。

## 要改題目？

內容的來源是 [`lesson.json`](lesson.json)（字組、簡報文字、題庫都在裡面），用 `zi-yin-zi-xing` skill 的兩支腳本重新產生：

```bash
python3 <skill>/scripts/build_game.py empty-city/lesson.json empty-city --force
NODE_PATH=<pptxgenjs 所在的 node_modules> node <skill>/scripts/build_deck.js empty-city/lesson.json empty-city/空城計字音字形.pptx
```

也可以直接改 [`index.html`](index.html) 的「課程內容」區塊或在 PowerPoint 裡改簡報——但之後重跑腳本會蓋掉直接改的地方，
所以兩種方式擇一就好。
