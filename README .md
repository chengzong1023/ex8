# Week 8 — ARIA v5.0: Matai'an Three-Act Auditor

## Event Overview
**2025 馬太鞍溪堰塞湖事件** (Matai'an Creek Barrier Lake, Hualien County)

| Date | Event |
|------|-------|
| Jul 21, 2025 | Typhoon Wipha triggers massive landslide → barrier lake forms (~200 m deep) |
| Sep 11, 2025 | Lake reaches peak area ~86 ha |
| Sep 23, 2025 14:50 | Lake breaches → 15.4M m³ released in 30 min → 18+ fatalities |

---

## Reproducible STAC Item IDs

```python
PRE_ITEM_ID  = "S2A_MSIL2A_20250615T023141_R046_T51QUG_20250615T070417"
MID_ITEM_ID  = "S2C_MSIL2A_20250911T022551_R046_T51QUG_20250911T055914"
POST_ITEM_ID = "S2B_MSIL2A_20251016T022559_R046_T51QUG_20251016T042804"
```

| Act | Date | Cloud Cover | Key Feature |
|-----|------|-------------|-------------|
| PRE  | 2025/06/15 | 8.5%  | Original forest, no anomaly |
| MID  | 2025/09/11 | 13.5% | Barrier lake peak ~86 ha |
| POST | 2025/10/16 | 2.5%  | Lake drained; Guangfu sediment visible |

---

## Detection Results

| Mask | Area (km²) | Method |
|------|-----------|--------|
| C1 Barrier Lake | 1.046 | Turbid water NIR rule (nir_mid < 0.15) + spatial gate west of 121.33°E |
| C2 Landslide Source | 23.816 | NIR Drop + SWIR, best F1 = 0.235 (nir_drop > 0.10, swir_post > 0.20) |
| C3 Debris Flow (Guangfu) | 3.221 | NDVI Drop + BSI Change, lon > 121.35°E gate |

---

## Coverage Gap Discussion

W3 避難所與 W7 瓶頸節點的覆蓋範圍以花蓮市為中心，距光復鄉約 30 公里，導致以下三個缺口：

1. **地理缺口**：W3/W7 的空間範圍未涵蓋光復鄉座標
2. **風險模型缺口**：W4 未將萬榮上游列為堰塞湖高風險區
3. **網路拓撲缺口**：W7 不含台9線馬太鞍溪橋節點

空間連接結果：W3 命中 13 個避難所、W7 命中 0 個瓶頸、Guangfu overlay 命中 4/5 節點。
W8 的 Guangfu overlay 正是為填補此缺口而建立。

---

## AI Diagnostic Log

### 問題 1：Mid 時間窗口幾乎全是雲，如何找到可用場景？
颱風季（8–9 月）雲量高，直接查詢 `cloud_cover < 20%` 回傳 0 筆。
**解法**：放寬至 `cloud_cover < 40%`，回傳 7 筆候選，再用 TCI 預覽人工確認谷地可見度。
選定 9/11 場景，因其雲層集中於東側海岸，馬太鞍溪谷上空清晰，且日期與 NCDR 湖面峰值吻合。

### 問題 2：C2 山崩遮罩 F1 偏低（F1 = 0.235）
5 組閾值組合中最高 F1 僅 0.235，遠低於預期。
**原因分析**：地面真值點座標為手動估算，部分「山崩像素」採樣到鄰近河床砂洲，
導致 swir_post 值偏低，閾值無法有效區分山崩與穩定植被。
**改善方向**：引入 W4 坡度資料（slope > 15°）作為額外過濾條件，可減少假陽性。

### 問題 3：API quota 超過，無法呼叫 Gemini
新申請的 Gemini API key 免費額度為 0，呼叫 `gemini-2.0-flash` 回傳 429 錯誤。
**解法**：將 prompt 貼至 Gemini 網頁版手動取得簡報，存至 `output/14_gemini_operational_brief.txt`。

---

## Output Files

```
EX8/
├── Week8-Student.ipynb          # 主分析 notebook
├── data/
│   ├── shelters_hualien.gpkg    # W3 避難所（花蓮縣）
│   ├── top5_bottlenecks.gpkg    # W7 Top-5 瓶頸節點
│   └── guangfu_overlay.gpkg     # W8 光復鄉關鍵節點
└── output/
    ├── 07_lake_mask.png
    ├── 08_landslide_threshold_grid.png
    ├── 09_debris_mask.png
    ├── 10_three_masks.png
    ├── 12_coverage_gap_map.png
    ├── 13_ai_advisor_prompt.txt
    ├── 14_gemini_operational_brief.txt
    └── mataian_detections.gpkg
```

---

## Environment Setup

```bash
# 啟動虛擬環境
gis-env\Scripts\activate

# 安裝套件
python -m pip install pystac-client planetary-computer stackstac rioxarray google-genai
```

`.env` 需包含：
```
STAC_ENDPOINT=https://planetarycomputer.microsoft.com/api/stac/v1
S2_COLLECTION=sentinel-2-l2a
MATAIAN_BBOX=121.28,23.56,121.52,23.76
TARGET_EPSG=32651
PRE_EVENT_START=2025-06-01
PRE_EVENT_END=2025-07-15
MID_EVENT_START=2025-08-01
MID_EVENT_END=2025-09-20
POST_EVENT_START=2025-09-25
POST_EVENT_END=2025-11-15
AI_API_KEY=your-gemini-api-key
```

> ⚠️ `.env` 已加入 `.gitignore`，不會上傳至 GitHub。
