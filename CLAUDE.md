# CLAUDE.md

## 專案目的

美國資金流向與流動性壓力觀察工具。抓取 FRED 與 Yahoo Finance 的公開資料存進 SQLite,再用 CLI 做事件研究,或用 Streamlit 儀表板瀏覽。

要回答的問題:**在某個事件日 (T0) 前後,哪些指標的變動相對過去 5 年明顯異常?**

**重要限制:本專案看不到真實的基金申贖流量。** 所有結論都是從價格、利率、利差等代理指標推論。新增文案或解讀時,不可寫成「資金確實流入/流出」。

## 常用指令

```bash
pip install -r requirements.txt

python monitor.py update                    # 抓資料寫入 monitor.db
python monitor.py study --t0 2026-11-12     # 事件研究,輸出 CSV 與 PNG
    # 選項: --pre 10  --post 10  --out out
python monitor.py --db 路徑 update          # --db 要放在子指令之前

streamlit run app.py                        # 儀表板
```

專案沒有自動化測試與 lint 設定。

## 架構

| 檔案 | 內容 |
|---|---|
| `monitor.py` | 資料定義、抓取、SQLite 儲存、事件研究計算、CLI |
| `app.py` | Streamlit 儀表板,匯入並重用 `monitor.py` |
| `glossary.py` | 儀表板的中文指標說明與解讀文字 |

資料流:FRED / Yahoo → `monitor.cmd_update` → `monitor.db` → `load_wide` → `event_table` → CLI 或儀表板。

儀表板分五個分頁:總覽、短期資金輪動、中期現金與流動性、壓力指標、事件研究。

### 資料

- 資料庫只有一張表 `obs(series, date, value)`,主鍵 `(series, date)`,以 `INSERT OR REPLACE` 更新。
- `SERIES`:事件研究用的指標(信用利差、公債殖利率、資金市場、波動、股票、場邊現金)。格式為 `(來源, 代碼, kind, stress_dir, 標籤)`。
  - `kind`:`level` 以差值計算變動,`price` 以百分比計算。
  - `stress_dir`:`+1` 上升為壓力,`-1` 下降為壓力,`0` 方向不明。
- `ETFS`:資產類別 ETF,只供儀表板的熱力圖、走勢與比價使用,不進事件研究表。資料庫中的序列名為 `ETF_<代號>`。
- 抓取起始日為 `START = 2020-01-01`。
- FRED 不需 API key。FRED 代碼是憑記憶填寫的,抓不到資料時先到 fred.stlouisfed.org 查證。

### 事件研究邏輯 (`event_table`)

- 交易日曆以 SPX 為準,週頻序列向後補值最多 7 列。
- T0 若非交易日,取它之前最近的一個交易日。
- 比較起點為 T-`pre`;百分位是拿本次變動與事件窗之前最多 5 年 (`LOOKBACK_OBS`) 的同長度滾動變動比較。樣本少於 `MIN_HISTORY` 則為 NaN。
- 落在前後 5% (`EXTREME_PCT = 95`):符合壓力方向標 `STRESS`,其他情況標 `extreme`。

## 修改時要同步的地方

- **新增指標**:`monitor.SERIES` 加一筆,並在 `glossary.IND` 用同一個 key 補 `name/what/read/dir`。`dir` 要與 `stress_dir` 一致。要上儀表板圖表或卡片,還要改 `app.py` 裡的 `panels` / `cards`。
- **新增 ETF**:`monitor.ETFS` 與 `glossary.ETF_INFO` 都要加。
- **新增比價**:`app.py` 的 `ratios` 與 `glossary.RATIO_INFO` 都要加,key 必須完全相同。比價圖固定為 2×3 格,超過 6 組要調整版面。
- `app.py` 直接呼叫 `monitor.cmd_update`、`load_wide`、`event_table`,改這些函式的簽名或回傳值時要一起改。

## 注意事項

- `TGA`、`RESERVES` 原始單位是百萬美元,儀表板圖表除以 1000 顯示;`RRP` 本身是十億美元。
- 週頻資料會落後數日,不適合用來解讀單日事件。
- 介面文字與指標說明用繁體中文;CLI 輸出與 `monitor.py` 註解用英文。
- `monitor.db` 與 `out/` 是產出物,已列入 `.gitignore`。
