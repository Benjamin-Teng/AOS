<!-- markdownlint-disable MD033 MD041 -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/poster/hero-dark.png">
  <img src="assets/poster/hero-light.png" width="100%"
    alt="AOS。One agent. Many computers.（同一位 Agent，許多台電腦）圍著紅圍巾的米白色像素機器人 Pip，在桌上型電腦旁揮手。
    電腦螢幕裡也有一對同樣的綠眼睛。">
</picture>

# AOS：為 AI Agent 構想的作業系統

[English](README.md) · 繁體中文

**[AOS 架構規格書第一版](ARCHITECTURE.zh_tw.md)**

我們希望你換了工具或電腦，同一位 Agent 仍能從上次停下的地方繼續工作。

Pip 是 AOS 的吉祥物，帶著記憶晶片從一台電腦走到另一台。

## 願景

AOS 想做到下面三件事，目前都還沒做出來。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/poster/vision-dark.svg">
  <img src="assets/poster/vision-light.svg" width="100%"
    alt="三個願景的插圖。1：Pip 出現在桌機螢幕，接著出現在筆電上。
    2：畫著時鐘的記憶晶片，兩側是實心與空心方塊。
    3：一台電腦連到手機、AI 伺服器與儲存設備。">
</picture>

1. **身分（Identity）**：不論換到哪台電腦，都會是同一位 Agent。
2. **記憶（Memory）**：工作歷史與排程會跟著 Agent 走，像隨身帶著一塊晶片。
3. **基礎設施（Infrastructure）**：一台電腦將能連到多種硬體節點。圖中的 AI 伺服器只是舉例。

## 發展路線圖

> **專案願景**｜以下三個階段都還在規劃中，功能尚未上線。

![Agent 觀察虎鯨、帶著記憶晶片跨站，最後串聯不同設備。][islands]

### 短期｜唯讀觀察工作流程

開發仍以 Orca 為主。AOS 預計在背景以唯讀方式觀察工作流程，
不修改檔案，也不接手操作。

### 中期｜換工具也能延續工作

切換工具後，同一位 Agent 將能保有原本的身分、工作歷史與排程。
例如，你在一套工具裡排好的任務，換到另一套工具也能查看。

### 長期｜跨電腦調度工作

長期目標是以 Linux kernel 為基礎，打造獨立的 Agent 作業系統。
每台硬體都能成為 Agent 可調度的工具節點。
例如，Agent 可以在你的桌機上工作，把需要大量運算的任務交給 AI 伺服器。

[islands]: assets/aos-islands.png
