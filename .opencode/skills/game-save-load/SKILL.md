---
name: Game Save Load
description: 為客語大富翁網頁加入 localStorage 存檔與讀檔功能時使用。
---

# 存檔／讀檔 Skill

## 使用時機
當使用者要求「存檔」「讀檔」「記住遊戲進度」時套用。

## 實作規範（對應 `index.html`）
1. 使用單一 key：`hakkaMonopolySave_v1`，內容為 JSON，含 `version: 1` 與 `savedAt`。
2. 快照欄位：`testerId`、`round`、`maxRounds`、`currentPlayerIndex`、`players`、`tilesState`、`soundEnabled`、`learningLog`，以及 `#game-log` 內每一列 `innerText` 組成的 `log` 陣列。
3. 不序列化 `activeQuiz`、`activeQuizContext`、`pendingLandingAction`、`isRolling` 等暫態；讀档時重設為 `null` / `false`。
4. `saveGame()`：寫入 localStorage 後呼叫 `addLog('💾 遊戲進度已存檔')`。
5. `loadGame()`：
   - 無存檔或格式版本不符時，呼叫 `addLog` 提示，不改動狀態。
   - 還原後隐藏登入彈窗、同步 `#display-tester-id`、清空並重建 `#game-log`。
   - 重設骰子顯示為 `🎲`，再呼叫 `renderBoard()`、`updateUI()`、`updateLearningStatsUI()`、`updateBoardSize()`。
   - 依 `soundEnabled` 同步 `#sound-text` 與 `#sound-icon`。
6. 按鈕位置：桌面控制區（`#btn-save`、`#btn-load`）與行動底欄（`#m-btn-save`、`#m-btn-load`）。

## 參考來源
- https://github.com/localForage/localForage （localStorage/IndexedDB 封裝）
- https://github.com/mehditalebi01/monopoly （localStorage 存讀檔實作）
- https://github.com/Dimitriuses/monopoly-forge （可重現的存檔/恢復）

## 驗收
存檔後重新整理頁面，點讀檔可回到相同回合、玩家金錢/信用/位置、地產狀態、學習歷程與訊息紀錄。
