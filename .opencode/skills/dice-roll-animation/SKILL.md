---
name: Dice Roll Animation
description: 為客語大富翁網頁強化擲骰子動畫、點數滾動與结果顯示時使用。
---

# 擲骰動畫 Skill

## 使用時機
當使用者要求「擲骰動畫」「骰子滾動」「強化擲骰回饋」時套用。

## 實作規範（對應 `index.html`）
1. 找到 `rollDice()`，保留既有 `playSound('dice')`、`gameState.isRolling` 鎖與 `movePlayerSteps()` 流程。
2. 骰子元素為 `#dice1`、`#dice2`，行動版狀態為 `#m-dice`，結果文字為 `#dice-result-text`。
3. 擲骰期間：
   - 為兩顆骰子加上 `.dice-rolling` class（CSS 抖動 + 缩放脈衝）。
   - 用 `setInterval` 每 60–80ms 隨機切換 1–6，製造滾動錯覺。
4. 結束時：移除 `.dice-rolling`，加 `.dice-pop` 短暫彈跳，写入最終點數、更新 `#dice-result-text` 與 `#m-dice`，再呼叫 `movePlayerSteps()`。
5. 不可使用外部套件，動畫以 CSS keyframes + 原生 JS 完成，以保持 GitHub Pages 靜態部署可用。

## 參考來源
- https://github.com/Dimitriuses/monopoly-forge （動態骰子、deterministic seed）
- https://github.com/HumanSean/javascript-monopoly （中文大富翁擲骰/移動動畫）

## 驗收
擲骰時骰子會滾動抖動，停止後有彈跳，點數與步數正確顯示，且不會重複觸發。
