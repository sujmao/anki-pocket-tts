# anki-pocket-tts

用 Pocket TTS 為 Anki 牌組批次生成音訊。已在 4,930 張卡片上跑通。

## 管線

```
allocation.csv ──→  generate   ──→  tts_output/  ──→  write   ──→  Anki
  (唯一資料源)      (逐行調 pocket)   (mp3 + manifest)    (AnkiConnect)
```

兩個腳本並行：generate 產 MP3，write 搬進 collection.media 並更新卡片 `au` 欄位。

## 資料格式

### allocation.csv

一行一卡。generate 和 write 都讀這個檔。

```csv
note_id,no,deck,text,engine,voice,filename
1784289102729,s01p1v01f01,MyDeck::Sub,What time will we go?,pocket,anna,s01p1v01f01_pocket_anna.mp3
```

| 欄位 | 說明 | 需要改？ |
|------|------|---------|
| `note_id` | Anki note ID | 從 Anki 匯出 |
| `no` | 卡片編號 | 自行定義 |
| `deck` | 所屬牌組 | 改成你的 |
| `text` | TTS 要唸的文字 | 從卡片欄位取 |
| `engine` | 固定 `pocket` | 不用 |
| `voice` | Pocket TTS 語音名 | 改成你要用的 |
| `filename` | 輸出檔名，必須含 `_pocket_` | 格式照抄，編號自訂 |

### manifest.csv

generate 產的，記錄每個檔案的 hash。`--resume` 靠它判斷哪些已完成。

```csv
no,filename,voice,engine,hash,bytes,duration_ms
s01p1v01f01,s01p1v01f01_pocket_anna.mp3,anna,pocket,d41d8cd9,18432,2100
```

## 語音分配

Pocket TTS 目前可用語音取決於你安裝的版本。均勻分配到卡片上，避免單一語音觸發限速。

本專案用了 4 種女聲：`anna`, `caro_davy`, `fantine`, `vera`，每種 ~1,233 張。

## 腳本

三個腳本，全部放在倉庫 `scripts/` 目錄下作為參考實作。直接拿去改。

### generate.py

```powershell
python generate.py --all            # 全量生成
python generate.py --all --resume   # 從中斷處繼續（比對 manifest hash）
python generate.py --all --limit 500  # 只生成前 500 張
python generate.py --no s01p1v01f01   # 單張重新生成
python generate.py --all --dry-run    # 預覽，不實際生成
```

邏輯：讀 allocation → 逐行 `pocket --voice X "text" --output tts_output/filename` → 寫 manifest。

`--resume` 時：檔案存在 + hash 相同 → skip。檔案不存在或 hash 不同 → 重新生成。

### write.py

```powershell
python write.py --interval 5 --batch 100
```

邏輯：每 5 秒掃 `tts_output/` → ffprobe 驗證新檔案 → 複製到 `collection.media` → 透過 AnkiConnect 更新 `au` 欄位 → 記錄進度到 `writer_state.json`。

必須跟 `generate.py` 同時跑。

### progress.ps1

```powershell
.\progress.ps1
```

每 30 秒查 AnkiConnect，顯示進度條：

```
[###############-------------] 3586/4930 (72.7%)
```

## 驗收

```powershell
# tts_output 檔案數
(ls tts_output/*.mp3).Count

# collection.media 檔案數
(ls $env:APPDATA/Anki2/*/collection.media/*_pocket_*.mp3).Count

# Anki 卡片 au 欄位匹配數（透過 AnkiConnect 查詢）
python -c "..."  # 或用 progress.ps1 最後一行的數字
```

三項等於 allocation 行數 = 完成。

## 環境依賴

| 項目 | 本專案用的 | 你需要改的 |
|------|-----------|-----------|
| AnkiConnect URL | `http://127.0.0.1:8765` | 通常一樣 |
| collection.media 路徑 | `%APPDATA%/Anki2/260809_nd_kkr/collection.media` | 改成你的 profile |
| 音訊欄位名 | `au` | 改成你卡片模板的欄位 |
| 文字欄位名 | `ta_text` | 改成你放句子文字的那個欄位 |
| Pocket TTS 語音 | `anna`, `caro_davy`, `fantine`, `vera` | 換成你安裝的 |
| OS | Windows | Mac/Linux 改路徑即可，其他一樣 |

## 規模參考

| 指標 | 數值 |
|------|------|
| 卡片數 | 4,930 |
| 語音數 | 4 |
| 每語音卡片 | ~1,233 |
| 總耗時 | ~2 小時 |
| 中斷次數 | 1（靠 manifest hash 無損恢復） |

## 常見問題

| 現象 | 原因 | 處理 |
|------|------|------|
| generate 輸出停在某一行 | Python stdout 緩衝，實際還在生 | `ls tts_output/*.mp3 | wc -l` 看檔案數有沒有在漲 |
| write 連不上 AnkiConnect | Anki 沒開或 AnkiConnect 沒裝 | 確認 Anki 執行中，瀏覽器開 `http://127.0.0.1:8765` |
| `--resume` 全部重來 | manifest 遺失 | 確認 `tts_output/tts_manifest.csv` 存在 |
| Pocket TTS 回傳錯誤 | 文字含特殊字元 | 對文字做 escape，或跳過該卡手動處理 |
