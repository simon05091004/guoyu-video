# 康軒六年級國語影音庫

康軒版國小六年級國語每一課的 YouTube 補充影片索引。
21 課、139 支連結，全數以 YouTube oembed 逐支驗證可播放（2026-09-02）。

- 線上版：https://simon05091004.github.io/guoyu-video/
- 成品：[`index.html`](index.html) —— 單一 HTML、零外部相依（只用 Google Fonts），可直接 GitHub Pages 出。
- 維護腳本：[`tools/`](tools/)（抓課次生字、搜新片、驗連結、重建頁面），流程見 [`tools/README.md`](tools/README.md)。

## 內容

每一課分兩組：**課本直搭**（照康軒課次拍的朗讀、導讀、語詞修辭、完整課堂）與
**延伸補充**（課文背後的地方、人物、成語、文體寫作）。
另有學期切換、全文搜尋、分類篩選、5 分鐘內快篩、收藏、深淺色與列印版。

## 第六課〈珍珠奶茶〉搶答遊戲

[`bubble-tea/`](bubble-tea/) 是六上第六課的中英雙語搶答遊戲（Kahoot 風格）：平板掃 QR code 就能玩，
不用 App、不用登入、不用伺服器。24 題含排序題與配對題，每題中英文並列。
老師投影 [`bubble-tea/host.html`](bubble-tea/host.html) 顯示 QR code，用法見 [`bubble-tea/README.md`](bubble-tea/README.md)。
另外可選擇性開啟**全班即時排行榜**（Firebase Realtime Database，約五分鐘設定；不設定就是單機模式，功能不受影響）。

## 第八課〈狐假虎威〉字音字形搶答

[`fox-tiger/`](fox-tiger/) 是六上第八課的字音字形搶答，玩法同上（掃 QR code、可開全班即時排行榜）。
34 題、八關：第一到第七關對照課本「字音字形」的 ①～⑦（寓遇、赫嚇、遂逐、諷楓、蔽幣弊、妨仿彷訪、誘透），
第八關綜合找錯字。題型有看注音選國字、看國字選注音、配對、找錯字，答案用大字楷書顯示。
老師投影 [`fox-tiger/host.html`](fox-tiger/host.html)，說明見 [`fox-tiger/README.md`](fox-tiger/README.md)。

## 第九課〈空城計〉字音字形搶答

[`empty-city/`](empty-city/) 是六上第九課的字音字形教材：抄寫簡報＋搶答遊戲，做法同第八課。
37 題、十一關：第一到第十關對照課本「字音字形」的 ①～⑩（旗期欺棋、幟識織、崗綱剛、崗、姓性、倘淌徜躺趟、
僮撞憧幢、撤撒、諸緒、丞承），第十一關綜合找錯字。內容來源是 [`empty-city/lesson.json`](empty-city/lesson.json)，
說明見 [`empty-city/README.md`](empty-city/README.md)。

## 第十課〈耶誕節〉字音字形搶答

[`christmas/`](christmas/) 是六上第十課的字音字形教材：抄寫簡報＋搶答遊戲，做法同第八、九課。
31 題、八關：第一到第七關是七組字（耶邪、郊效、祥詳洋徉烊、劈壁臂璧、辯辨辮辦瓣、貧貪、稍梢俏消銷），
第八關綜合找錯字。內容來源是 [`christmas/lesson.json`](christmas/lesson.json)，說明見 [`christmas/README.md`](christmas/README.md)。

## 第十一課〈下午茶風波〉字音字形搶答

[`tea-party/`](tea-party/) 是六上第十一課的字音字形教材：抄寫簡報＋搶答遊戲，36 題、十一關（楓諷、潑撥、莓霉梅、灌罐觀、
釀壤讓、乞迄屹、煥換渙喚、橇撬、鈴玲伶聆、迴迥，加綜合挑戰）。內容來源是 [`tea-party/lesson.json`](tea-party/lesson.json)。

## 第十二課〈橘子〉字音字形搶答

[`tangerine/`](tangerine/) 是六上第十二課的字音字形教材：抄寫簡報＋搶答遊戲，39 題、十二關（廂相、淒棲、隧遂燧、卯卵、貫慣、
岔盆、欄攔瀾爛、柵刪珊、陰蔭、扔仍、悶，加綜合挑戰）。內容來源是 [`tangerine/lesson.json`](tangerine/lesson.json)。

## 課次注意事項

- 六上（第十一冊）12 課。**115 學年度第十二課由〈祕密花園〉換成〈橘子〉**，其餘與 114 學年度相同。
- 六下（第十二冊）**自 113 學年度改版後為 9 課**（舊版 11–12 課）。網路上多數六下影片仍是舊版課次，
  本庫一律**對課名不對課次**。
- 文體標記是依課名與生字判讀的，非官方分類。
- 影片皆為他人上傳的公開內容，可能隨時下架；每張課卡都附「在 YouTube 搜這一課」作為退路。
