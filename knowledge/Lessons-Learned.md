# Lessons Learned

## 2026-07-26

### AI Chat Coach

### 問題
Electron 主程序沒有載入 index.html。

### 原因
建立 BrowserWindow 後沒有呼叫 loadFile()。

### 解決方案
建立視窗後立即載入畫面。

### 下次避免
建立 Electron 專案時先完成基本模板。