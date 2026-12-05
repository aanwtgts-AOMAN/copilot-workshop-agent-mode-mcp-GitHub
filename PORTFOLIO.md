![工作坊完成徽章](https://img.shields.io/badge/GitHub_Copilot_實戰工作坊-已完成-1F883D?style=for-the-badge&logo=githubcopilot&logoColor=white)
# 待辦清單 Web App

這是在 **GitHub Copilot 實戰工作坊**中完成的待辦清單 Web App。專案以日常待辦管理為題，實作新增、完成與清除事項等互動，並透過瀏覽器儲存資料，重新開啟頁面也能延續使用。

## 線上展示

[開啟待辦清單 Web App](https://reimagined-space-chainsaw-gxrv9qp6pv6r39w99-5500.app.github.dev/)

## 功能

- 新增待辦事項，空白內容不會新增。
- 勾選或取消勾選待辦；完成項目會顯示刪除線並淡化。
- 刪除單筆待辦事項。
- 一次清除所有已完成事項；清除前會顯示確認對話框，沒有已完成事項時按鈕會停用。
- 顯示未完成事項數量，並在清單為空時提供提示。
- 將待辦資料保存在瀏覽器 `localStorage`，重新整理後仍可保留。
- 使用置中卡片式版面，並支援手機螢幕。

## 技術

- 使用純 HTML、CSS 與原生 JavaScript。
- 不使用前端框架或外部套件。
- 待辦資料以瀏覽器 `localStorage` 儲存。
- 以 HTML 表單與原生 DOM API 建立互動，不需伺服器或建置流程即可在瀏覽器執行。

## 開發方式

- **GitHub Copilot Agent Mode**：以功能需求描述目標，協助規劃並修改 HTML、CSS 與 JavaScript；每次改動後檢查差異並確認功能。
- **MCP**：透過 Microsoft Learn MCP 查詢官方文件，並透過 GitHub MCP 讀取 issue、協助建立 Pull Request。
- **Agentic workflow**：開發過程曾使用 `.github/prompts/fix-issue.prompt.md` 作為可重複執行的 issue 處理劇本，涵蓋讀取 issue、提出計畫並等待確認、建立分支、修改與驗證、提交推送及建立 Pull Request。

## 我學到什麼

- 將需求寫清楚，有助於 Agent Mode 聚焦在目標與必要變更。
- 先檢視並確認修改計畫，再讓代理執行，可以維持開發範圍可控。
- 透過原生 DOM 事件與 `localStorage`，可以完成不依賴框架的互動式前端功能。
- MCP 能讓開發流程連結官方文件與 GitHub issue／Pull Request。
- 把重複的 issue 處理步驟整理成 workflow，能讓分支、驗證與程式碼審查流程更一致。
