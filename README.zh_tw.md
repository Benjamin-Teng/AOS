<!-- markdownlint-disable MD033 -->
<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo/aos-cream.svg">
    <img src="assets/brand/logo/aos-ink.svg" width="320"
      alt="像素風格的 AOS 字標，中間的 O 是機器人 Pip">
  </picture>
</h1>

[English](README.md) · 繁體中文

**[AOS 架構規格書第一版](ARCHITECTURE.zh_tw.md)**

![桌上型電腦的螢幕顯示 AOS 字樣。][desktop]

AOS 是為 AI Agent 構想的作業系統。我們希望你換了工具或電腦，
同一位 Agent 仍能從上次停下的地方繼續工作。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/icon/pip.svg">
  <img src="assets/brand/mascot/pip.png" width="200"
    alt="Pip，米白色的像素機器人，有綠色眼睛，頭頂亮著橘燈">
</picture>

Pip 是 AOS 的吉祥物，帶著記憶晶片從一台電腦走到另一台。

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

[desktop]: assets/aos-desktop.png
[islands]: assets/aos-islands.png
