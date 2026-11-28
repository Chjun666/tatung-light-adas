# 夜間車載前後燈光偵測與三車型來車辨識系統

大同大學���訊工程學系專題｜纯前端 Canvas 實作，零外部相依、零 GPU、零深度學習。

- 線上展示：`index.html`
- 即時 Demo：`demo.html`
- 下載區：`downloads/`（專題報告 docx、簡報 pptx、A0 海報 pdf、全套打包 zip）

## 演算法流程

`V = max(R,G,B)` → Top-hat 局部背景相減 → 連通元件 → 光暈峰值切分 → 幾何配對
→ 尺度不變量 `K = spanPx / dy` 車型分類 → 兩階段單眼測距 → 相對光通量眩光判定 → 分級告警
