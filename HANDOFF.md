# 交接筆記：Prompt injection 解說網站

## 檔案
- `prompt-injection.html`：整個網站，單一 HTML 檔，深色 3D 風格，英文內容。Three.js r128 和 GSAP 3.12.5 從 cdnjs 載入。
- `images/01…06-*.jpg`：6 張 Gemini 生成的插圖，網頁會自動載入。
- `gemini-image-prompts.md`：這 6 張圖的生成提示詞。
- 線上版本：claude.ai artifact https://claude.ai/artifact/D5waHRiEY4aK7d1paqKN8R
  （artifact 裡的主檔名是 `index.html`，內容跟這裡的 `prompt-injection.html` 相同）

## 本機開啟
雙擊 `prompt-injection.html` 即可。也可以在這個資料夾執行 `python -m http.server 8765`，再打開 http://localhost:8765/prompt-injection.html

## 已完成（2026-12-15）
- 首頁文字原本置中、壓在 3D 核心上，改成靠左：`.hero .wrap{width:100%}`
- 手機版（寬度 ≤900px）按示範的 Play／Step 時，畫面會自動捲動到最新訊息（`follow()` 函式）。使用者自己捲走後不會被拉回來。
- 「The numbers」區塊的 3D 核心移到右上：場景設定 `SC.numbers`
- 放進 6 張圖。檔名從 .png 改成 .jpg，HTML 和提示詞檔都已同步更新。
- 已在桌機（1280／1440／1920 寬）和手機（iPhone 13）上測試：示範動畫、Direct／Indirect 切換、防禦層、時間軸都正常，沒有任何 JS 錯誤。CDN 載入失敗或開啟「減少動態效果」時，會改用靜態背景，互動功能照常運作。

## 還可以改進的地方（都是小問題）
- 「The numbers」的標題佔滿整個寬度，3D 核心還是會稍微蓋到標題右半邊。
- 「Where it hides」區塊有 3D 飄浮卡片在文字後面飛過，畫面略雜。
- 手機版為了省電，3D 場景用較低解析度繪製（`small` 時 pixelRatio=1），核心邊緣有點鋸齒。
