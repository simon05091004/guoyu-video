# 下午茶風波 字音字形大挑戰 · Sounds & Shapes Quiz

六上第十一課〈下午茶風波〉的字音字形教材：先投影抄寫簡報讓學生抄進作業簿，抄完再用平板掃 QR code 玩搶答遊戲。
題目照課本「字音字形」的十組字出，玩法和第八～十課一樣。

- **投影頁（老師）**：[`host.html`](host.html) — QR code、房號、選關與即時排行榜
- **遊戲（學生）**：[`index.html`](index.html) — 平板掃碼後開啟的頁面
- **抄寫簡報**：[`下午茶風波字音字形.pptx`](下午茶風波字音字形.pptx)

線上版（GitHub Pages）：

```
https://simon05091004.github.io/guoyu-video/tea-party/host.html   ← 投影這一頁
https://simon05091004.github.io/guoyu-video/tea-party/            ← 學生玩的頁面
```

## 抄寫簡報

14 張：封面（十組字一覽）、抄寫方法、①～⑩ 每組一張（田字格大字標楷體、注音、部首、語詞、「訣」說明怎麼分辨）、
抄完再檢查（六個最容易錯的地方）、上場挑戰（按鈕直接開啟遊戲投影頁）。每張都有講者備忘稿。

## 內容

36 題，十一關。第一到第十關對照課本的 ①～⑩，第十一關綜合挑戰：

| 關卡 | 字組 | 讀音 | 題數 |
| --- | --- | --- | --- |
| 一 | 楓・諷 | 楓 ㄈㄥ；諷 ㄈㄥˋ | 3 |
| 二 | 潑・撥 | 潑 ㄆㄛ；撥 ㄅㄛ | 3 |
| 三 | 莓・霉・梅 | 都唸 ㄇㄟˊ | 3 |
| 四 | 灌・罐・觀 | 灌、罐 ㄍㄨㄢˋ；觀 ㄍㄨㄢ | 3 |
| 五 | 釀・壤・讓 | 釀 ㄋㄧㄤˋ；壤 ㄖㄤˇ；讓 ㄖㄤˋ | 3 |
| 六 | 乞・迄・屹 | 乞 ㄑㄧˇ；迄 ㄑㄧˋ；屹 ㄧˋ | 3 |
| 七 | 煥・換・渙・喚 | 都唸 ㄏㄨㄢˋ | 4 |
| 八 | 橇・撬 | 橇 ㄑㄧㄠ；撬 ㄑㄧㄠˋ | 3 |
| 九 | 鈴・玲・伶・聆 | 都唸 ㄌㄧㄥˊ | 3 |
| 十 | 迴・迥 | 迴 ㄏㄨㄟˊ；迥 ㄐㄩㄥˇ | 3 |
| 十一 | 綜合挑戰 | 找錯字（煥然冰釋、活撥、發莓、天讓之別）、比讀音 | 5 |

## 即時全班排行榜

和其他課的遊戲共用同一個 Firebase 專案（[`firebase-config.js`](firebase-config.js) 已填好），
房號各自隨機產生；平板上的成績用 `tp11.` 開頭的 localStorage，和其他課分開。
設定與安全說明見 [`../bubble-tea/README.md`](../bubble-tea/README.md)。

## 要改題目？

內容的來源是 [`lesson.json`](lesson.json)，用 `zi-yin-zi-xing` skill 的兩支腳本重新產生：

```bash
python3 <skill>/scripts/build_game.py tea-party/lesson.json tea-party --force
NODE_PATH=<pptxgenjs 所在的 node_modules> node <skill>/scripts/build_deck.js tea-party/lesson.json tea-party/下午茶風波字音字形.pptx
```

也可以直接改 [`index.html`](index.html) 的「課程內容」區塊或在 PowerPoint 裡改簡報——但之後重跑腳本會蓋掉直接改的地方，
所以兩種方式擇一就好。
