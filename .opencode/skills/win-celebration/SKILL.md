---
name: Win Celebration
description: 為客語大富翁加入獲勝／答題正確的彩紙慶祝動畫時使用。
---

# 勝利慶祝動畫 Skill

## 使用時機
當使用者要求「勝利動畫」「慶祝效果」「答對有慶祝」時套用。

## 實作規範（對應 `index.html`）
1. 以純 JS + CSS 建立 `celebrateConfetti(count, duration)`：在 `document.body` 建立小色片 `<i class="confetti-piece">`，隨機水平位置、延遲、旋轉、顏色，动画結束後移除元素。
2. CSS 使用 `@keyframes confettiFall`（translateY / rotate / opacity），`position: fixed; top: -20px; z-index: 9999; pointer-events: none`，避免影響版面與點擊。
3. `triggerVictory()` 顯示 `#modal-victory` 後呼叫 `celebrateConfetti(80, 2600)`。
4. `submitQuizAnswer()` 答對分支呼叫 `celebrateConfetti(24, 1500)` 作為小獎勵。
5. 不依赖外部 CDN；GitHub 來源仅作为設計參考，以保持離線與 GitHub Pages 可用。

## 參考來源
- https://github.com/catdad/canvas-confetti （高效能彩紙動畫設計參考）

## 驗收
獲勝彈窗出現時有彩紙落下；答對時有短暫小慶祝；彩紙不會阻礙按鈕點擊且會自動清理。
