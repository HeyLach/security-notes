---
title: "Nmap 常用指令速查"
date: 2026-06-03
tags: ["nmap", "reconnaissance", "network"]
categories: ["tools"]
draft: false
---

## 基本掃描

```bash
# 快速掃描常見 1000 個 port
nmap <target>

# 掃描全部 65535 個 port
nmap -p- <target>

# 指定 port 範圍
nmap -p 80,443,8080 <target>
```

## 服務版本偵測

```bash
# 版本偵測 + OS 偵測 + script 掃描
nmap -sV -O -sC <target>

# 積極模式（包含上面全部）
nmap -A <target>
```

## 常用掃描類型

| 指令 | 說明 |
|------|------|
| `-sS` | SYN stealth scan（預設，需 root） |
| `-sT` | TCP connect scan |
| `-sU` | UDP scan |
| `-sN` | NULL scan |
| `-sF` | FIN scan |

## 輸出格式

```bash
# 存成各種格式
nmap -oA scan_result <target>   # .nmap .xml .gnmap

# 只存 XML（用 nmap2md 或 nmap-parse-output 處理）
nmap -oX result.xml <target>
```

## 速度調整

```bash
# T0 最慢，T5 最快（預設 T3）
nmap -T4 <target>
```

## 常用腳本

```bash
# 掃描 HTTP 相關
nmap --script http-title,http-headers <target>

# 掃描 SMB 漏洞
nmap --script smb-vuln* -p 445 <target>
```
