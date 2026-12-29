# myrichstock

每個交易日用 GitHub Actions 抓台股 ETF 股價，透過 Telegram 發送日報：

- **報價**：0050、00631L（元大台灣50正2）、00685L（群益臺灣加權正2）的收盤價、漲跌、近一年配息與殖利率
- **今年以來漲幅**：00631L、00685L 和集保受益人數前五名的主動式 ETF（每週依集保資料自動重新排名），主動式另外列出成立以來的績效；都是含息報酬，每年從第一個交易日自動重新算（年份看收盤日，12/31 的日報拖到 1/1 才發也不會算錯）
- **高股息估價**：00878、00919、0056、00713，用近一年配息算殖利率，低於目標買價就提醒「快買進」

每一檔的近一年配息都會從 Yahoo 自動計算（自動判斷月配／季配／半年配／年配），配息金額變了也不用改程式。
最新一天的收盤價、漲跌以證交所「每日收盤行情」為準（收盤後當天就有；Yahoo 的台股日線半夜常缺最新一天）；歷史股價和配息用 Yahoo。

## 設定

1. 在 repo 的 Settings → Secrets and variables → Actions 新增 `TELEGRAM_TOKEN`、`CHAT_ID`
2. 要監控的股票、目標殖利率都在 `main.py` 最上面
3. `NOTIFY_EVERY_DAY = False` 可以改成只在有買點或出錯時才發送

## 排程

GitHub 的排程常常延遲好幾個小時、甚至被跳過（2026 年下半年起很嚴重），所以每個交易日排三次（台灣 14:05、17:05、20:05）。
程式會記住上次發送的資料日期，同一天的資料只發一次；沒有新資料（休市或 Yahoo 還沒更新）就等下一次。

- 日報只用已經收盤的資料：台灣 14:00 前執行時，今天的盤中價格不算，報的是上一個交易日的收盤
- 標題是收盤日，實際發送時間寫在下一行
- 某一檔抓不到最新一天的資料時，會在那一檔註明「只有 MM/DD 的資料」
- 手動執行一定會發送，而且不影響自動日報

### 想準時收到：用外部排程呼叫

GitHub 的排程不準，可以改用外部排程服務（例如 [cron-job.org](https://cron-job.org)）在每個交易日台灣時間 14:30 呼叫 GitHub API：

- 網址：`https://api.github.com/repos/jiehong933-tech/myrichstock/actions/workflows/daily_check.yml/dispatches`
- 方法：`POST`
- 標頭：`Accept: application/vnd.github+json`、`Authorization: Bearer <token>`
- 內容：`{"ref":"main","inputs":{"auto":"true"}}`

token 用 GitHub 的 fine-grained personal access token，只開這個 repo 的 **Actions: Read and write** 權限。
帶 `auto=true` 的呼叫會跟 GitHub 排程一樣「同一天只發一次」，兩邊同時保留也不會重複。

## 出錯時

抓不到股價、Telegram 發送失敗，或 Yahoo 資料超過 14 天沒更新時，Telegram 會收到「抓取失敗」的訊息，GitHub Actions 也會亮紅燈並寄信通知。
如果排程被 GitHub 停用（Actions 頁面出現 “This scheduled workflow is disabled”），按 **Enable workflow** 重新啟用即可。
