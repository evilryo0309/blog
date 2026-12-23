# 作品集 Portfolio

這裡列出我的作品，新的在前。除非條目另外說明，日期是 repo 的第一個 commit。2017 和 2018 年的七個 Unity 專案例外，日期取自專案自己的檔案記錄的最早建立時間，2021 年 4 月才上傳到 GitHub。標示「私有 private」的 repo 沒有公開，所以只有說明，沒有連結。畫面截圖用的都是示範資料。

My projects, newest first. Each date is the repo's first commit unless the entry says otherwise, except for the seven Unity projects from 2017 and 2018. Those dates are the earliest creation dates recorded in each project's own files, and I uploaded the projects to GitHub in April 2021. Repos marked private have a description but no link, and every screenshot shows demo data.

## 2026

### nonnai

2026-12-12 · Python、FastAPI、Next.js、SQLite、本地 LLM · 私有 private

這是一個實驗，只在我自己的筆電上跑過，資料全是模擬的。它是為餐廳店長設計的 AI Agent，回答「成本為什麼變高、哪道菜最常被剩下」這類問題。計算都交給工具做，回答前會逐一確認每個數字都查得到來源。

An experiment that has run only on my own laptop, on simulated data. It is an AI agent designed for restaurant managers, and it checks that every number in an answer has a source.

<img src="assets/nonnai.png" alt="NonnAI 用模擬資料和錄製的模型回覆，回答培根蛋黃麵這週賣了幾份，右側的紀錄顯示第一版草稿的數字驗證未通過，重寫後才通過" width="640">

### ledgerly

2026-09-28 · TypeScript、React、Vite、Firebase · 私有 private

一家人共用的記帳 PWA，有月報表、預算和淨資產。預算用到 80% 或 100% 時會發手機通知，另外附一個本機 MCP server，可以讓 Claude 記帳和查帳。

A money ledger for one family, with monthly reports and budget alerts, on Firebase's free plan.

<img src="assets/ledgerly-add.png" alt="Ledgerly 記帳畫面，示範資料" width="240">
<img src="assets/ledgerly-reports.png" alt="Ledgerly 報表畫面，示範資料" width="240">
<img src="assets/ledgerly-budgets.png" alt="Ledgerly 預算畫面，示範資料" width="240">

### kinder-track

2026-09-25 · TypeScript、React、Vite、Firebase · 私有 private

給一間幼兒園用的點名 PWA。老師在平板上點名，也可以替孩子選一隻怪獸或恐龍當夥伴；行政人員可以看所有班級、修正紀錄、匯出 CSV。

A roll-call app for one kindergarten, built for tablets, on Firebase's free plan.

<img src="assets/kinder-track-roll-call.png" alt="kinder-track 點名畫面，示範資料" width="400">
<img src="assets/kinder-track-circle.png" alt="kinder-track 早安圈畫面，示範資料" width="280">

### ai-coding-crash-course

2026-09-17 · TypeScript、React Router、SQLite、Drizzle · 私有 private

Matt Pocock 的 AI Hero 課程練習 repo，包含課程的起始專案，以及我自己做的一版課程儀表板練習。

Practice for Matt Pocock's AI Hero course on coding with AI, with the course's starter project and my version of its dashboard exercise.

### ian-ags

2026-08-16 · Python、Markdown · 私有 private

我的 Claude Code 工作設定，包含 skills、agents 和 hooks，其中部分 skills 改自別人的專案。部署腳本可以先試跑，也可以回復到上一次部署。

My Claude Code setup of skills, agents and hooks, with some skills adapted from other people's projects and a deploy script that can roll back.

### OS scheduler experiment

2026-05-30 · C、Linux kernel · 私有 private

研究作業系統怎麼把 CPU 時間分給同時執行的程式。我修改 Linux 6.8 kernel 的排程器，讓程式可以要求優先使用 CPU，再讓三個相同的計算程式搶同一顆 CPU，比較完成時間。平分 CPU 時，三個程式各花約 9.4 秒。讓其中一個優先後，它只花約 3.0 秒，另外兩個仍然約 9.4 秒。日期是實驗開始的日子。

A study of how an operating system shares the CPU between running programs. I changed the Linux 6.8 scheduler so that a program can ask for priority, then timed three identical programs on one CPU. With equal shares, each took about 9.4 seconds. With priority, one took about 3.0 seconds and the other two still took about 9.4.

### [ostep-homework](https://github.com/evilryo0309/ostep-homework)

2026-03-05 · C、Python

OSTEP 官方作業的 fork。我的解答在 `playground` 分支，涵蓋 CPU 排程、虛擬記憶體、執行緒和檔案系統。我也 fork 了官方範例程式 [ostep-code](https://github.com/evilryo0309/ostep-code)，在同名分支重新排版第 2 章的範例，並補上註解。日期是我在 ostep-homework 的第一個 commit。

A fork of the official OSTEP homework, with my answers on the `playground` branch. I also forked the official sample code, where I reformatted and commented the chapter 2 examples on a branch of the same name.

## 2024

### [Web_Scraping_in_Python_Selenium_Scrapy_ChatGPT_Prize_2024](https://github.com/evilryo0309/Web_Scraping_in_Python_Selenium_Scrapy_ChatGPT_Prize_2024)

2024-05-19 · Python、BeautifulSoup、Selenium、Scrapy

網頁爬蟲課程的練習，從 BeautifulSoup 和 XPath 開始，再到 Selenium 和 Scrapy。

Course exercises in web scraping, from BeautifulSoup to Selenium and Scrapy.

## 2022

### [DatingApp](https://github.com/evilryo0309/DatingApp)

2022-10-29 · C#、ASP.NET Core、Angular、SQLite

全端課程的交友網站練習，後端是 ASP.NET Core 6 Web API，前端是 Angular，用 JWT 登入。

A dating site built along a full-stack course, with an ASP.NET Core API and an Angular front end.

### [SockTuto](https://github.com/evilryo0309/SockTuto)

2022-06-19 · C++、Linux、epoll

C++ socket 程式練習，分成幾個獨立的小專案：把 TCP 和 UDP 包成類別、用 epoll 處理多個連線的 TCP server、每個連線開一個執行緒的小型 HTTP server，最後是 UDP 收發和接收 syslog 的程式。

C++ socket exercises, each a separate small project: TCP and UDP wrapper classes, a TCP server on epoll, a small HTTP server with one thread per connection, and UDP and syslog programs.

## 2021

### [ShaderDevelopmentFromScratchForUnityWithCg](https://github.com/evilryo0309/ShaderDevelopmentFromScratchForUnityWithCg)

2021-04-10 · ShaderLab、Cg、Unity · 2021 年 4 月上傳 uploaded April 2021

Unity shader 課程的練習，八個章節共 49 個 shader。repo 裡沒有可靠的製作日期，所以用上傳日期。

Practice from a Unity shader course, with 49 shaders across eight chapters.

### [MASM-tools](https://github.com/evilryo0309/MASM-tools)

2021-04-04 · MASM、DOS

學 MASM 組合語言時從網路上收集的 DOS 工具，不是我寫的程式。

DOS tools I collected from the web while learning MASM assembly, not my own code.

## 2020

### [FSharpTechBook2017](https://github.com/evilryo0309/FSharpTechBook2017)

2020-10-30 · F#、.NET Core

跟著 Visual F# 2017 的書做的練習，內容是第 2 章的八個主控台範例。

Eight console examples from chapter 2 of a Visual F# 2017 book.

## 2019

### [maven-project](https://github.com/evilryo0309/maven-project)

2019-08-28 · Java、Maven

Jenkins 課程範例專案的 fork，我用它試 Maven 的 checkstyle 外掛設定，並修正 checkstyle 警告。日期是我自己的第一個 commit。

A fork of a Jenkins course project, where I tried Maven checkstyle settings and fixed checkstyle warnings.

## 2018

### [glitch-garden](https://github.com/evilryo0309/glitch-garden)

2018-01-28 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

還沒完成的花園防禦遊戲，做了選單、設定畫面和角色動畫，還沒有關卡內的玩法。

An unfinished garden defense game with menus, options and character animations.

### [laser-defender](https://github.com/evilryo0309/laser-defender)

2018-01-18 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

2D 太空射擊遊戲，敵機會排成隊形進攻。

A 2D space shooter with enemy formations.

### [block-breaker](https://github.com/evilryo0309/block-breaker)

2018-01-07 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

跟著教學做的打磚塊遊戲，共三關。

A brick breaker game with three levels, made by following a tutorial.

### [number-wizard-ui](https://github.com/evilryo0309/number-wizard-ui)

2018-01-06 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

猜數字遊戲的按鈕介面版，有開始、遊戲和結束等四個場景。

The number guessing game again, with buttons and four scenes.

## 2017

### [text101](https://github.com/evilryo0309/text101)

2017-12-29 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

文字冒險遊戲，用狀態機控制劇情。日期是舊版的，未完成的新版沒有記錄建立日期。

A text adventure driven by a state machine.

### [number-wizard](https://github.com/evilryo0309/number-wizard)

2017-12-28 · C#、Unity · 2021 年 4 月上傳 uploaded April 2021

猜數字遊戲，玩家心裡想一個 1 到 1000 的數字，由電腦用二分搜尋來猜。

A game where the computer guesses your number between 1 and 1000 by binary search.

### [tdd-practice](https://github.com/evilryo0309/tdd-practice)

2017-09-05 · C#、Unity、NUnit · 2021 年 4 月上傳 uploaded April 2021

在 Unity 裡練習測試驅動開發，用 34 個測試做出一條生命值愛心列。

Test-driven development practice in Unity, building a heart health bar with 34 tests.
