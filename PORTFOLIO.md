# 作品集 Portfolio

這裡列出我的作品和學習紀錄，新的在前。日期是 repo 的第一個 commit。2017 和 2018 年的七個 Unity 專案例外，日期取自專案自己的檔案記錄的最早建立時間，2021 年 4 月才上傳到 GitHub。標示「私有 private」的 repo 沒有公開，所以只有說明，沒有連結。畫面截圖用的都是示範資料。

My projects and study history, newest first. Each date is the repo's first commit, except for the seven Unity projects from 2017 and 2018. Those dates are the earliest creation dates recorded in each project's own files, and I uploaded the projects to GitHub in April 2021. Repos marked private have a description but no link, and every screenshot shows demo data.

## 2026

### nonnai

2026-12-12 · Python、FastAPI、Next.js、SQLite、本地 LLM · 私有 private

跑在餐廳店內主機上的 AI Agent，回答店長「成本為什麼變高、哪道菜最常被剩下」。計算都交給工具做，模型回答前會逐一驗證每個數字，原始資料不離開店。目前是最小版，用的是模擬資料。

An AI agent that runs on a restaurant's own machine and checks every number before it answers, now a minimal version on simulated data.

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

Matt Pocock 的 AI Hero 課程練習 repo，目前只有課程的起始專案。

The starter project for Matt Pocock's AI Hero course on coding with AI.

### ian-ags

2026-08-16 · Python、Markdown · 私有 private

我的 Claude Code 工作設定，包含 skills、agents 和 hooks，其中部分 skills 改自別人的專案。部署腳本可以先試跑，也可以回復到上一次部署。

My Claude Code setup of skills, agents and hooks, with some skills adapted from other people's projects and a deploy script that can roll back.

### dojo

2026-06-28 · Markdown、Python · 私有 private

個人學習基地，用來放學習計畫和每週進度，再用 Python 腳本產生進度看板。

My learning base, with study plans, weekly progress notes and a script that builds the progress board.

### OSTEP_notebooklm

2026-03-10 · PDF、純文字 · 私有 private

把作業系統教科書 OSTEP 的章節和範例程式整理成可以匯入 NotebookLM 的教材。

Chapters and sample code from the OSTEP textbook, prepared as sources for NotebookLM.

### NCU_os

2026-03-07 · C、Linux kernel · 私有 private

中央大學資工系「作業系統」課程的作業和期末專題。期末專題修改 Linux 6.8 kernel，加了自己的 system call 並調整行程排程。

Coursework for an operating systems class at National Central University, ending in a Linux 6.8 kernel patch.

### [ostep-homework](https://github.com/evilryo0309/ostep-homework)

2026-03-05 · C、Python

OSTEP 官方作業的 fork。我的解答在 `playground` 分支，涵蓋 CPU 排程、虛擬記憶體、執行緒和檔案系統。日期是我自己的第一個 commit。

A fork of the official OSTEP homework, with my answers on the `playground` branch.

### [ostep-code](https://github.com/evilryo0309/ostep-code)

2026-03-02 · C

OSTEP 官方範例程式的 fork。我在 `playground` 分支重新排版第 2 章的範例，並補上註解。日期是我自己的第一個 commit。

A fork of the official OSTEP sample code, where I reformatted and commented the chapter 2 examples on the `playground` branch.

### CU_ml

2026-01-24 · Python、Jupyter Notebook · 私有 private

Coursera 上科羅拉多大學波德分校機器學習專項課程的教材和 lab，搭配 ISLP 課本。我寫完了前兩份 lab，ISLP 第 2 章的筆記由 Claude 撰寫。

Materials for CU Boulder's machine learning specialization on Coursera, where I did the first two labs and Claude wrote the textbook notes.

## 2025

### GT_CS6200

2025-12-17 · C、pthreads、socket · 私有 private

自學喬治亞理工 CS6200「作業系統導論」的紀錄，收了到 pthreads 為止的課程逐字稿和測驗截圖，並寫了第一份習題的多執行緒和 socket 程式。

Course transcripts from Georgia Tech's CS6200, Introduction to Operating Systems, with my C programs for the first problem set.

### StickerSmash

2025-06-16 · TypeScript、React Native、Expo · 私有 private

跟著 Expo 官方教學做的手機 app，選一張照片、貼上 emoji 貼圖，再存回相簿。

A mobile app from the Expo tutorial that puts emoji stickers on a photo and saves it.

<img src="assets/stickersmash.jpg" alt="StickerSmash 選貼圖的畫面，用教學內附的範例照片" width="240">

### CU_nws

2025-04-06 · Python、Linux、Jupyter Notebook · 私有 private

Coursera 上科羅拉多大學波德分校網路系統專項課程的筆記和 lab，從連結層、網路層一路到應用層，再到 Linux 和雲端網路。

Notes and labs for CU Boulder's network systems specialization, from the link layer to cloud networking.

## 2024

### CU_dsa

2024-09-08 · Python、Jupyter Notebook · 私有 private

Coursera 上科羅拉多大學波德分校資料結構與演算法專項課程的筆記和程式作業，包含排序、雜湊、樹、圖和動態規劃。

Notes and programming assignments for CU Boulder's data structures and algorithms specialization.

### CU_dsf

2024-09-07 · R、Jupyter Notebook · 私有 private

Coursera 上科羅拉多大學波德分校統計推論專項課程的筆記，內容是第一門課的機率論。

Notes on probability theory, from CU Boulder's statistical inference specialization.

### [Web_Scraping_in_Python_Selenium_Scrapy_ChatGPT_Prize_2024](https://github.com/evilryo0309/Web_Scraping_in_Python_Selenium_Scrapy_ChatGPT_Prize_2024)

2024-05-19 · Python、BeautifulSoup、Selenium、Scrapy

網頁爬蟲課程的練習，從 BeautifulSoup 和 XPath 開始，再到 Selenium 和 Scrapy。

Course exercises in web scraping, from BeautifulSoup to Selenium and Scrapy.

## 2023

### next-app

2023-11-27 · TypeScript、Next.js、Prisma、MySQL、NextAuth · 私有 private

Next.js 14 App Router 的練習專案，試做登入、資料庫、圖片上傳和寄信。

A Next.js 14 practice project covering sign-in, a database, image upload and email.

### gcp_cloud_build

2023-04-28 · Google Cloud Build、Docker、Cloud Run、GKE · 私有 private

Google Cloud Build 的部署範本。推一個 git tag，就會打包 Docker image，再部署到 Cloud Run 或 GKE。

Cloud Build templates that turn a git tag into a deploy on Cloud Run or GKE.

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

### [leetcode-csharp](https://github.com/evilryo0309/leetcode-csharp)

2021-10-17 · C#、.NET 5

用 C# 寫 LeetCode，完成第 1 到第 4 題。

LeetCode problems 1 to 4 solved in C#.

### [CSharpExercises](https://github.com/evilryo0309/CSharpExercises)

2021-09-21 · C#、.NET 5

csharpexercises.com 的 C# 練習題，答案是另一位作者寫的。我把分開的檔案合併成一個 `Program.cs`，替每題補上題目連結，再加上 `Debug.Assert` 檢查。我自己的 commit 從 2021-10-22 開始。

Another author's answers to exercises from csharpexercises.com, which I merged into one program and gave `Debug.Assert` checks.

### [ShaderDevelopmentFromScratchForUnityWithCg](https://github.com/evilryo0309/ShaderDevelopmentFromScratchForUnityWithCg)

2021-04-10 · ShaderLab、Cg、Unity · 2021 年 4 月上傳 uploaded April 2021

Unity shader 課程的練習，八個章節共 49 個 shader。repo 裡沒有可靠的製作日期，所以用上傳日期。

Practice from a Unity shader course, with 49 shaders across eight chapters.

### [evilryo0309.github.io](https://github.com/evilryo0309/evilryo0309.github.io)

2021-04-05 · Jekyll、GitHub Pages

更早的個人部落格，留有一篇文章，寫為什麼要開始記錄學習足跡。[網站](https://evilryo0309.github.io/)還開著。

My earlier blog on GitHub Pages, with one post on why I started keeping a learning trail.

### [evilryo0309](https://github.com/evilryo0309/evilryo0309)

2021-04-05 · Markdown

我的 GitHub 個人首頁。

My GitHub profile page.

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
