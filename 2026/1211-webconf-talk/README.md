# 兩年長出近 500 個 AI 專案，我們如何守住身分、品質與資安

> WebConf Taiwan 2026

## 活動資訊

| 項目     | 內容                                                           |
| -------- | -------------------------------------------------------------- |
| 活動     | [WebConf Taiwan 2026](https://webconf.tw/)                     |
| 日期     | 2026-12-11（Day 1）15:20 – 16:05                               |
| 地點     | 瓶蓋工廠台北製造所（POPOP Taipei）M 棟                         |
| 長度     | 45 分鐘                                                        |
| 語言     | 中文                                                           |
| 議程     | <https://webconf.tw/agenda?speaker=bo-yi-wu>                   |
| 主題標籤 | AI Agent、Backend、DevOps、Security                            |
| 投影片   | [slides-zh.html](./slides-zh.html)（41 頁，附講者備註）        |

## 講者

**吳柏毅（appleboy）**
聯發科技 後端架構工程師

## 議程簡介

2025 年 1 月，公司內部每月的不重複 AI 專案是 183 個；22 個月後，這個數字成長到 593 個。沒有人規劃要長出這麼多專案，它們是 Claude Code、Skill 與各家新工具普及之後自然湧現的。生態系長得太快，無法由上而下控制，平台團隊真正能設計的，是讓它健康生長的規則。

呼應 WebConf 2026 年度主題「湧現」與 Tagline **AGENT・CONNECTIONS・CODE**：

| Tagline     | 要回答的問題           | 規則                                                       |
| ----------- | ---------------------- | ---------------------------------------------------------- |
| AGENT       | 誰能用？               | 每個 Agent 都有可撤銷的身分，每次 AI 呼叫都經過 AI Gateway |
| CONNECTIONS | 能接什麼？             | 每個能力都以 Skill + MCP 接入，邊界明確                    |
| CODE        | 寫出來的東西能不能信？ | 每一行 code 都經過 AI 守門，人只在關鍵點介入               |

## 投影片章節

| 頁數  | 章節                         | 重點                                                         |
| ----- | ---------------------------- | ------------------------------------------------------------ |
| 4–10  | 軟體開發流程變化             | Skill 成為開發規範、PR Preview、AGENTS.md、Coverity 與 Trivy |
| 11–13 | 管理團隊的開發進度           | 看流程狀態而非問進度、CI 串起 Jira、MCP 串接 Gitea 與 Jira   |
| 14–21 | 如何管理及導入 MCP           | API Key 寫死問題、MCP OAuth、Gateway 守入口                  |
| 22–26 | 如何管理 Agent               | Coding CLI Agent 佔七成以上用量、CCH 統一管理 CLI 工具       |
| 27–35 | AuthGate 身分認證            | Device Flow + PKCE、Token 自助管理、稽核日誌、專案 API Key   |
| 36–41 | 兩個月導入全公司             | 四階段里程碑、引導流程取代 OAuth 表單、總結                  |

## 聽眾收穫

- 看見 AI 普及後專案數量與形式如何爆發，以及哪些風險會跟著被放大
- 「規則勝過控制」的平台思維：設計機制比要求自律更有效
- Web Service、CLI、MCP Server 在無瀏覽器場景下的認證選型與 Token 生命週期治理
- 以 MCP Gateway 管理 MCP 接入，讓每個 Token 只能存取它該存取的服務
- 專案數量暴增時，如何用 AI Review 與 CI 守住品質與資安

## 標籤

`Emergence` `AI Gateway` `MCP` `OAuth 2.0` `Device Flow` `AI Code Review`
