---
title: "Web 資安學習路線"
date: 2026-06-03
tags: ["roadmap", "web", "learning"]
categories: ["roadmap"]
draft: false
---

## 入門階段

### 必備基礎

- [ ] HTTP 協議（請求/回應結構、Header、Cookie、Session）
- [ ] HTML / JavaScript 基礎
- [ ] 瀏覽器開發者工具使用
- [ ] Linux 基本指令

### 第一個工具

- [ ] **Burp Suite Community** — 攔截、修改請求
- [ ] **OWASP ZAP** — 免費替代方案

## 核心漏洞類型（依 OWASP Top 10）

| 漏洞 | 練習平台 |
|------|---------|
| SQL Injection | SQLi-labs、DVWA |
| XSS | XSS Game by Google |
| CSRF | WebGoat |
| IDOR | PortSwigger Web Academy |
| XXE | PortSwigger Web Academy |
| SSRF | PortSwigger Web Academy |

## 練習平台

### 新手友善

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — 最推薦，免費且有互動式 lab
- [TryHackMe](https://tryhackme.com) — 引導式學習
- [DVWA](http://www.dvwa.co.uk/) — 本地部署練習環境

### 進階

- [HackTheBox](https://hackthebox.com) — 競技型靶機
- [PentesterLab](https://pentesterlab.com) — 以漏洞為主的練習

## 推薦資源

### 書籍

- *The Web Application Hacker's Handbook* — 系統性學 Web 安全
- *Real-World Bug Hunting* — Bug Bounty 實戰

### 線上課程

- PortSwigger Academy（免費）
- TCM Security Web Hacking（付費，CP 值高）

## 里程碑目標

1. 完成 DVWA 全部題目（Low → High）
2. 完成 PortSwigger Academy 所有免費 lab
3. 解出第一個 CTF web 題
4. 第一個 Bug Bounty 報告
