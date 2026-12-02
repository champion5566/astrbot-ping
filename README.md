# AstrBot keep-alive

使用 GitHub Actions 自我接力作為主要保活來源，錯峰 schedule 作為斷鏈看門狗。Render 服務網址存放在 Secret `RENDER`。

## 執行方式

`.github/workflows/keep-alive.yml` 每小時第 7、27、47 分鐘排程觸發，也支援 workflow_dispatch。正式任務持續 35 分鐘，每 240 秒探測一次，Job 逾時為 40 分鐘。在第 28 分鐘探測之後，透過具 actions: write 權限的 GITHUB_TOKEN 發送一次 workflow_dispatch，嘗試啟動下一棒。本輪會繼續運行至 35 分鐘。不同 run 可重疊。

進入迴圈前，任務會查詢同一 workflow、同一分支的 in_progress 與 queued runs。若存在啟動時間在 20 分鐘內、run ID 較小的候選者，就正常跳過並記錄到 Summary。較小 run ID 優先可避免同時啟動的候選者互相退讓。這是 API 狀態檢查，無法提供資料庫交易式的互斥保證。

正式接力不重試 POST，以免回應遺失時產生重複下一棒。失敗會記錄 HTTP 碼，本輪繼續探測，結束時標記失敗。後續可由下一次排程或手動執行恢復接力。GitHub 允許 GITHUB_TOKEN 觸發 workflow_dispatch，仍需以實際執行確認倉庫政策。[GitHub 官方說明](https://docs.github.com/en/actions/how-tos/writing-workflows/choosing-when-your-workflow-runs/triggering-a-workflow)

開始正式接力時，在 **Actions → AstrBot LINE keep-alive → Run workflow** 保留 relay_test 為 false，relay_parent 留空。

## 短測

手動設定 relay_test=true，可執行短測。第一棒等待 10 秒後 dispatch 同一 workflow，並保留約 30 秒供子任務檢查 guard。子任務收到 relay_parent 後，只記錄接收結果或由 guard 正常跳過，會結束且不繼續 dispatch。此模式可驗證 HTTP 204、新 run 是否產生，以及 guard 是否正常。

relay_parent 由自動接力填入。正式運行時不用自行設定。

## 觀測與診斷

在 **Actions → AstrBot LINE keep-alive → 選擇執行 → Summary** 查看 UTC 開始時間、HTTP、curl exit code、curl time_total、實際經過秒數、探測間隔、本輪最大間隔及接力 HTTP 狀態。

最大間隔僅涵蓋同一 run，跨 run 需比對時間戳。curl time_total 是最後一次傳輸的計時，Wall time 包含重試與等待。

探測、guard 與接力會產生 Check Run annotations，可透過 gh API 查詢。GitHub REST API 與 gh run view 沒有直接取得 Job Summary 正文的專用介面。

```bash
job_id=123456789
check_id=$(gh api "repos/champion5566/astrbot-ping/actions/jobs/$job_id" --jq '.check_run_url | split("/")[-1]')
gh api --paginate "repos/champion5566/astrbot-ping/check-runs/$check_id/annotations" \
  --jq '.[] | {title, message}'
```

自動排程必須獨立查證，手動或接力 dispatch 成功只能驗證 dispatch 路徑。

```bash
gh api 'repos/champion5566/astrbot-ping/actions/runs?event=schedule&per_page=10' \
  --jq '{total_count, runs: [.workflow_runs[] | {id, event, status, conclusion, created_at}]}'
```

如要停止自我接力，先在 Actions 停用 workflow，再取消所有執行中與排隊的 runs。重新啟用後可手動啟動第一棒。

GitHub schedule、runner 及 dispatch 都可能延遲。接力無法保證任意時刻都有小於五分鐘的請求間隔。Render Free 仍受閒置休眠、每月 workspace 共享 750 instance hours 及維護限制。[GitHub schedule 文件](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Render Free 文件](https://render.com/docs/free)
