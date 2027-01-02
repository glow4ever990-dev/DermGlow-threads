# DermGlow｜Threads 與 Instagram 自動發布系統 — 交接說明 v1

最後更新：2026-12-17（v1.3）
專案位置：本機 ~/threads-autopost ＋ GitHub 倉庫 glow4ever990-dev/DermGlow-threads
用途：黃金海岸美容工作室 DermGlow 的社群自動發文

**這個專案跟 Products-Pro／ReadSkin 引擎是兩回事**，不共用規則、不共用記憶、不共用帳號。
接手時工作目錄開在 `~/threads-autopost`，不要掛在 Products-Pro 底下。
專屬記憶在 `~/.claude/projects/-Users-nndd-threads-autopost/memory/`。

## 一句話

把文案和圖片丟進 `~/threads-autopost`，雙擊「同步到雲端」，GitHub 上的程式每天中午、晚上各發一串到 Threads，帶圖的同時發一份到 Instagram。

---

## 帳號與金鑰

| 項目 | 值 |
|---|---|
| Threads 帳號 | `glow4ever990`（DermGlow｜黃金海岸爛肌護理） |
| Instagram 帳號 | `dermglowskincare.au`（創作者帳號） |
| GitHub 帳號 | `glow4ever990-dev`（與主信箱隔離，不得使用 ay12n5@gmail.com） |
| 倉庫 | https://github.com/glow4ever990-dev/DermGlow-threads （公開，圖片要公開才發得出去） |
| Meta 應用 | DermGlow-Poster（應用程式編號 1630096471856817），同一應用內有 Threads、Instagram 兩個使用案例。後台：https://developers.facebook.com/apps/1630096471856817/use_cases/ （用 Chrome 已登入的那個 Facebook 帳號；glow4ever990@gmail.com 不是開發者帳號） |

GitHub Secrets（在倉庫 Settings → Secrets → Actions）：

- `THREADS_TOKEN` — Threads 金鑰，60 天到期，每月 1、15 號自動續期
- `IG_TOKEN` — Instagram 金鑰，60 天到期，2026-12-17 起跟 Threads 一起每月 1、15 號自動續期（只能續還沒過期的；已經過期就要去 Meta 後台重新產生）
- `GH_PAT` — 給續期用

外部定時：cron-job.org 每 30 分鐘打一次 GitHub API 觸發；它用的 PAT **2026-12-23 到期**，到期要換。

---

## 檔案怎麼放

一篇貼文 = 同一個編號的檔案，**不用建資料夾**：

```
084.txt      文案
084.jpg      第一張圖
084-2.jpg    第二張圖
085.mp4      影片（mp4／mov，最長 5 分鐘）
草稿086.txt  草稿，不會發出去
```

- 編號小的先發；想插隊就改成 `000`
- 檔名帶「草稿」兩個字＝不會發，改名拿掉才進隊列
- 圖片丟進資料夾後，背景服務會在 15 秒內自動編號（launchd：`com.dermglow.threads-autonumber`）

## 兩個雙擊圖示

- **新增一篇** — 開一個新的空白草稿；有沒編號的圖就先幫圖編號
- **同步到雲端** — 自動轉檔（HEIC/PNG→jpg）、簡轉繁、排版、檢查，然後上傳

## 發布節奏

一天 6 串（2026-12-25 從 2 串調上來）：布里斯本時間 9–11、11–13、13–15、17–19、19–21、21–23 點各一串，每個時段落在第一次觸發時發。觸發改由 GitHub 自帶定時（post.yml 的 schedule），不再需要 cron-job.org。改節奏在 `工具/post.py` 的 `SLOTS`。

超過 40 字自動切成一串長文：第一篇是 40 字內的鉤子，後面每篇約 120 字，每篇之間隨機停 40～90 秒。

**純圖貼文可以發**：只放圖、不放 txt 就是純圖（Threads 和 IG 都收）。「新增一篇」只會重開「有圖、草稿還空白」的那篇，不會把新文案編進已放行的純圖號碼。

---

## 文案規則（都寫在 `工具/文案口吻提示詞.md`）

1. **第一句一定要出現地名**（黃金海岸為主）；後面段落不重複。澳洲限定的東西（Chemist Warehouse、Coles）不用再加地名
2. **繁體台灣用語**：雷射（非激光）、皮秒雷射、脈衝光、雪梨、微血管、黃褐斑（肝斑）、纖維母細胞
3. **不打句號**，一句一行；段落之間空一行
4. 語氣詞 `～`、`！！`、`欸`、`啦` 放在情緒句，專業敘述保持乾淨
5. **emoji 一篇一到三個**；小紅書的 `[苦澀]` 這類代號一律清掉；不要用 `▫️1️⃣✅` 排清單
6. 店家口吻用「**我們**」，個人經歷的自述保留「我」
7. **只講效果和判斷**，不寫舒服、放鬆、療癒那套（那是 SPA 調性）
8. 結尾固定一個標籤 `#澳洲黃金海岸`；IG 另外自動補 `工具/ig標籤.txt` 裡的英文標籤

## 幾條鐵規（踩過雷）

- **不准擅自刪用戶放的圖片／影片／文案**，說「刪掉這篇」預設只刪文案
- **術語、方法名、成分名照抄**，不准換成「更好懂」的說法（曾把「泡頭」改成「按摩頭皮」，方向完全相反）
- **看到年份、年數就回報**，不要自己改數字（素材是 2024/2025 寫的，現在 2026）
- **不問圖片來源**，只看有沒有浮水印

---

## 最常出事的一件：隊列會空掉

到 2026-11-08 為止停更過四次，每次原因都一樣——使用者寫了草稿，但沒放行、沒同步，雲端沒東西可發。

**接手後每次對話先跑這一行**：

```
cd ~/threads-autopost && ls 草稿*.txt; ls [0-9]*.txt | wc -l; tail -2 posted/發布記錄.csv
```

草稿有東西就潤色放行；待發少於 5 篇就提醒使用者補素材；發布記錄最後一筆超過一天沒更新就是斷更了。

## 常見狀況

**沒在發文** — 九成是隊列空了：草稿沒放行，或放行了沒同步。檢查 `ls [0-9]*.txt`，再雙擊同步。

**API access blocked** — Threads 金鑰被 Meta 作廢。去 Meta 後台 → 使用案例 → Threads → 設定 → User token generator 重新產生，更新 `THREADS_TOKEN`。

**Meta 後台「無法儲存表單」** — 多半是輸入框要從下拉建議點選，不能打完直接按 Enter。

**IG 授權彈窗連不上** — Safari 會擋第三方 cookie，用 Chrome 做授權那一步。

**查現在接的是哪個帳號** — GitHub Actions → 「查帳號」→ Run workflow。

**推送被拒、或 403 Must have admin rights** — gh 的目前帳號被切到使用者另一個專案在用的那個了。修法：

```
gh auth switch -u glow4ever990-dev && gh auth setup-git && git push
```

倉庫遠端網址已經鎖定正確帳號，但 gh 的「目前帳號」是全域的，在別的專案切走了這裡還是會中招。

**「新增一篇」開出來是上一篇** — 已修。用 `open -n -F -a TextEdit` 開一個全新的 TextEdit 實例，上一篇的視窗就不會蓋在前面。

## 目錄

- `工具/post.py` — 發布主程式　`split.py` 切串　`ig.py` 發 IG　`tidy.py` 轉檔＋簡轉繁　`排版.py` 斷行　`check.py` 檢查
- `posted/` — 發完的檔案＋`發布記錄.csv`
- `原檔備份/` — HEIC/PNG 轉檔前的原檔
