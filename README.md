# 夜間車載前後燈光偵測與三車型來車辨識暨眩光預警系統

大同大學資訊工程學系專題｜純前端 Canvas 實作，零外部相依、零 GPU、零深度學習。

**線上瀏覽：** https://chjun666.github.io/tatung-light-adas/
**即時 Demo：** https://chjun666.github.io/tatung-light-adas/demo.html

## 系統功能

- 夜間前後車燈偵測（可見光單鏡頭）
- 三車型分類：大型車 / 小型車 / 機車
- 單眼測距（10–45 m）
- 眩光評估與過近距離分級告警
- 未開燈（過暗）偵測

## 演算法流程

`V = max(R,G,B)` → Top-hat 局部背景相減 → 連通元件 → 光暈峰值切分 → 幾何配對
→ 尺度不變量 `K = spanPx / dy` 車型分類 → 兩階段單眼測距 → 相對光通量眩光判定 → 分級告警

## 執行方式

直接開啟 `index.html`，或雙擊 `demo.html`。單一 HTML、零外部相依，不需伺服器或安裝環境。
