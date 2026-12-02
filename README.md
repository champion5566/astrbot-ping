# AstrBot keep-alive

外部 HTTP 定時器作為主要保活來源，GitHub Actions 提供備援探測。服務網址存放於 Actions Secret `RENDER`。

## GitHub Actions 備援

`.github/workflows/keep-alive.yml` 每 20 分鐘觸發，也可手動執行。每次運行 35 分鐘，以 240 秒為探測週期，Job 逾時為 40 分鐘。不同 run 可重疊。探測失敗後繼續執行，結束時若有失敗探測則將 Job 標記為失敗。

在 **Actions → AstrBot LINE keep-alive → 選擇一次執行 → Summary** 查看每次探測的 UTC 開始時間、HTTP、curl exit code、curl time_total、實際經過秒數、請求開始間隔及本輪最大間隔。最大間隔只涵蓋同一 run，跨 run 需比對時間戳。curl time_total 是最後一次傳輸的計時，Wall time 包含重試與等待。

每次探測也會產生 Check Run notice annotation，方便透過 GitHub API 查詢。GitHub REST API 與 `gh run view` 沒有直接取得 Job Summary 正文的專用介面，Summary 可在網頁查看，CLI 可改查 annotations。

```bash
# 填入待查的 GitHub job ID
job_id=123456789
check_id=$(gh api "repos/champion5566/astrbot-ping/actions/jobs/$job_id" --jq '.check_run_url | split("/")[-1]')
gh api --paginate "repos/champion5566/astrbot-ping/check-runs/$check_id/annotations" \
  --jq '.[] | select(.title | startswith("Keep-alive")) | {title, message}'
```

查詢自動排程觸發紀錄時使用 event 篩選。

```bash
gh api 'repos/champion5566/astrbot-ping/actions/runs?event=schedule&per_page=10' \
  --jq '{total_count, runs: [.workflow_runs[] | {id, event, status, conclusion, created_at}]}'
```

手動執行成功只能驗證探測流程。GitHub 說明 schedule 在高負載時可能延遲或被丟棄，且整點較容易遇到高負載。此 workflow 依需求維持 `*/20 * * * *`。啟用狀態及正確 YAML 無法保證排程準時觸發。[GitHub schedule 文件](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)

## cron-job.org 主保活配置

官方首頁說明服務免費且最短每分鐘可執行一次，因此每 4 分鐘符合頻率規格。官方 FAQ 說明請求逾時為 30 秒、回應讀取上限 64 KB，可通知執行失敗、恢復與自動停用。連續失敗超過 25 次可能自動停用，必須留意停用通知。限制查核日期為 2026-12-02。[官方首頁](https://cron-job.org/en/) · [官方 FAQ](https://cron-job.org/en/faq/)

最短操作路徑如下。

1. **cron-job.org → Sign up → 完成信箱驗證 → Login → Cronjobs → Create cronjob**。
2. URL 填入實際 Render 服務根網址，與 Secret `RENDER` 對應同一服務。啟用工作，Request method 選 GET。
3. Execution schedule 選每 4 分鐘。若使用自訂分鐘，填入 0、4、8、12、16、20、24、28、32、36、40、44、48、52、56，其他時間欄位選每個值。
4. Advanced 的 Timeout 如可設定，使用 30 秒。免費帳戶可用值以後台顯示為準。API 文件出現可配置的 requestTimeout 欄位與 300 秒範例，但未載明該值適用哪些帳戶，不能據此認定免費帳戶可設 60 秒。[API 文件](https://docs.cron-job.org/rest-api.html)
5. 啟用 failure、recovery、disabled 郵件通知。若可選通知門檻，建議連續 2 次失敗通知，並保留自動停用通知。
6. 先執行 GitHub workflow，或從瀏覽器開啟 Render 網址預熱，再進行 cron-job.org 的 Test run 並儲存。
7. 至 History 核對連續至少 10 次實際執行時間與狀態，記錄最大請求間隔。再確認至少兩個 GitHub 排程週期是否出現 schedule 紀錄及 LINE 實際收訊情況。

Render 冷啟動可能約一分鐘，超過 cron-job.org FAQ 所列的 30 秒逾時。首次 timeout 可以伴隨喚醒請求，後續四分鐘探測應重新確認恢復。若連續失敗或遭停用，查看 Render 健康與月用量，再預熱並重新啟用外部工作。單次 timeout 本身無法區分冷啟動與服務故障。[Render Free 文件](https://render.com/docs/free)

Render 官方列出閒置 15 分鐘休眠，以及每個 workspace 每月共享 750 免費 instance hours。月時數用盡會暫停免費服務，另有維護或重新啟動等限制。主保活與備援均無法保證服務永不休眠或永不中斷。
