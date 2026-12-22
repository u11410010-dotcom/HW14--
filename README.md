# 地球物理通論 · 期末報告｜從地震波，到重力場

- **報告人**：彭可安（臺北市立大學）
- **授課教師**：陳達毅
- **期末口頭報告**：2026.12.23（eeclass 地球物理通論 55106｜作業 14，佔 20%）
- **成品**：互動式網頁 `index.html` ＋ 4 分 56 秒影片 `assets/final-report.mp4` ＋ 字幕 `assets/final-report.srt`

> 這份資料夾是期末報告的完整交付：**網頁、影片、字幕、腳本、產生器與上傳文件**。  
> 上傳 YouTube／muse.ai 的完整步驟請看 [`上傳與muse.ai操作步驟.md`](上傳與muse.ai操作步驟.md)；影片逐段文字請看 [`video-script.md`](video-script.md)。

---

## 1. 交付清單

| 檔案／資料夾 | 大小 | 說明 |
|---|---:|---|
| `index.html` | 約 157 KB | 期末報告主網頁：單檔、可離線、RWD、深色地球物理風格，零外部 CDN |
| `assets/final-report.mp4` | 146.3 MB | 期末影片：4:56.23、1920×1080、24 fps、H.264 High + AAC 立體聲 |
| `assets/final-report.srt` | 7.8 KB | 影片字幕：UTF-8、103 條，供上傳 YouTube／muse.ai 使用 |
| `assets/poster.jpg` | 184 KB | 影片封面（1920×1080，由 s01 投影片轉出，可上傳為 YouTube 縮圖） |
| `video-script.md` | 21 KB | 影片腳本：14 段時間碼、標題、畫面重點、旁白全文與 103 條字幕 |
| `上傳與muse.ai操作步驟.md` | — | YouTube／muse.ai 上傳、連結回填 `REPORT_CONFIG`、GitHub Pages 部署與檢查清單 |
| `README.md` | — | 本文件：成品說明、重新產生方式、資料查核與 AI 使用聲明 |
| `build/` | 約 514 MB | 產生器原稿與中間檔（可重建全部成品；可刪，不影響網頁與影片播放） |

`build/` 內容：

```
build/
├── content.py          14 段標題、眉標與旁白（文字唯一來源）
├── make_audio.py       edge-tts 旁白合成 → audio/sNN.wav、audio/manifest.json
├── make_stl_fig.py     STL 投影片的程序化地形示意圖 → slides/stl_surface.png
├── slides_theme.py     投影片共用主題（1920×1080）
├── make_slides.py      14 張投影片 builder → slides/sNN.html、sNN.png
├── make_video.py       混音、字幕、變焦影片、燒字幕、封面、腳本（單一入口）
├── audio/              s01–s14.wav、manifest.json、mix.wav、mix.json、cache/
├── slides/             s01–s14.html / .png、stl_surface.png
├── cues/               final.ass（燒錄用）、cues.json（字幕與時間）
└── video/              s01–s14.mp4（無字幕變焦母片）、base.mp4（concat 後母片）、concat.txt
```

> 只想交作業：帶 `final-report/index.html` 與 `final-report/assets/` 即可（約 140 MB）。  
> `build/` 留著的好處：改旁白、改切句或重新燒字幕時不必從頭來（`--stage final` 約 3.5 分鐘）。

---

## 2. 影片規格（實測）

| 項目 | 數值 |
|---|---|
| 片長 | **4 分 56.23 秒**（296.232 s；7110 幀 @ 24 fps） |
| 畫面 | 1920×1080、24 fps、H.264 High、yuv420p、`faststart`（可邊下載邊播） |
| 音訊 | AAC LC、192 kb/s、48 kHz、立體聲（雙聲道相同訊號） |
| 響度 | 整合 −15.0 LUFS、真峰值 −1.5 dBTP；全片 mean_volume −15.1 dB、max_volume −1.4 dB |
| 旁白 | edge-tts `zh-TW-HsiaoChenNeural`、語速 +12%、14 段共 287.8 s |
| 結構 | 14 段 ×（前導 0.35 s ＋ 旁白音檔全長 ＋ 尾段 0.25 s）；段落之間約 1.5 s 自然停頓 |
| 畫面節奏 | 每段投影片 1.000→1.045 倍緩慢居中變焦；片頭 0.5 s、片尾 0.8 s 淡入淡出 |
| 字幕 | 繁中、103 條；ASS 燒錄版 46 px 微軟正黑體粗體＋半透明深色底框（MarginV 60）；另附 `.srt` |
| 章節 | 14 段，投影片右上角顯示 `NN / 14`；各段時間碼見 `video-script.md` |
| 檔案大小 | 146,256,297 bytes（約 146.3 MB）；總位元率約 3,949 kb/s |

### 影片段落

| # | 時間碼 | 長度 | 段落 | 重點 |
|---:|---|---:|---|---|
| 01 | 0:00–0:17 | 17.5 s | 開場 | 問候、報告主題與「五分鐘回顧」 |
| 02 | 0:18–0:34 | 16.9 s | 報告地圖 | 六個入口；核心句「用帶誤差的觀測回答看不見的地下問題」 |
| 03 | 0:34–0:55 | 20.6 s | 學期總覽 | 18 週時間軸與三條主線 |
| 04 | 0:55–1:18 | 22.9 s | 梁文宗 A | 法醫地震學、北韓六次核試、2017/09/03 震源反演與四個判別線索 |
| 05 | 1:18–1:41 | 23.5 s | 梁文宗 B | Mww 5.2／Mw 4.95、TAIGER 炸測、PGV 衰減式、2014 高雄氣爆 M_L≈2.38 與限制 |
| 06 | 1:41–2:05 | 24.0 s | 王禹翔 | 學術→政府→商業三階段；GPS／GIS／遙測；「跨領域不是否定過去」 |
| 07 | 2:05–2:30 | 24.2 s | 羅祐宗 | 五個問題、漂移修正與閉合迴圈、0.002 mGal/cm、沒有高程就沒有布蓋異常 |
| 08 | 2:30–2:55 | 25.6 s | 重力實驗 | 15 站次、5,499 s、閉合差 +0.00424 mGal、測點 26 Δg≈−0.183 mGal≈0.93 m 高度差 |
| 09 | 2:55–3:18 | 22.9 s | 折射震測 | 臨界角、直達波與折射波走時曲線、交叉距離 20.7 m |
| 10 | 3:18–3:42 | 23.5 s | 互動實作 | PGV、零常彈簧、折射三組試算；AI 舊答案的科學檢查 |
| 11 | 3:42–4:01 | 19.0 s | 琉球 STL | 15″ DEM → 封閉三角網格七步管線；垂直誇大 6 倍、161,276 面 |
| 12 | 4:01–4:17 | 16.1 s | 主題課程 | PyGMT、期中考、重力概念、Hugging Face Spaces、AI 工具鏈、課後延伸 |
| 13 | 4:17–4:39 | 22.7 s | 作品成績與 AI 工作流 | 11/15 已評分、權重 45%、加權 92.84；六步工作流 |
| 14 | 4:39–4:56 | 16.8 s | 心得結語 | 帶走的四件事與致謝 |

---

## 3. 網頁功能

`index.html` 是單一 HTML 檔（CSS／JS／SVG 全部內嵌），不載入任何外部 CDN、字型或函式庫；只有「填入 YouTube 連結後」才會載入 YouTube 嵌入播放器。

- **Hero 播放器**：`REPORT_CONFIG.youtubeUrl` 留空時播放本地 `assets/final-report.mp4`（含封面、下載 MP4、下載字幕按鈕）；填入 YouTube 網址後自動改為 `youtube-nocookie.com/embed/<id>`，並顯示「在 YouTube 觀看 ↗」；`museUrl` 填入後顯示「muse.ai 互動頁 ↗」。
- **章節**：Hero → 報告地圖 → 學期總覽（18 週時間軸）→ 三場演講（分頁切換：梁文宗／王禹翔／羅祐宗）→ 兩場實驗（重力／折射）→ 互動實作 → 琉球 STL → 主題課程 → 作品傳送門與成績 → AI 工作流 → 心得 → 參考資料。
- **五組互動試算與報告模式**：
  1. **PGV 衰減試算**：`PGV = 10^(−1.41·log10 X + 1.16·M_L − 6.63)`，含距離／規模預設與迷你對數圖。
  2. **自由空間／布蓋修正**：`Δg_corr = Δg + C_FA − C_BC`（`C_FA = 2g₀Δh/R`、`C_BC = 2πGρΔh`，ρ 預設 2670 kg/m³）。
  3. **折射震測試算**：`i_c = sin⁻¹(V₁/V₂)`、`x_cross = 2z√((V₂+V₁)/(V₂−V₁))`、直達波與折射波走時比較。
  4. **零常彈簧重力儀**：`F = mg = kx`，把 μGal 等級重力變化換成彈簧伸長（1 nm ↔ 20 μGal）。
  5. **琉球 3D 地形 STL**：Canvas/SVG 淺層 3D 示意，可拖曳旋轉、調整垂直誇大（示意模型，非真實 DEM）。
  6. **報告模式**：全螢幕逐段導覽（10 段 HUD，← → 翻頁、F 全螢幕、Esc 離開）。
- **RWD**：桌機、平板、手機（390×844 實測無橫向溢出）；頂部導覽列在手機可橫向滑動；表格與公式區在卡片內可橫向滾動。

### 預設初始值（12/22 以 Chrome 實測）

| 項目 | 初始輸出 |
|---|---|
| PGV（X = 10 km、M_L = 2.38） | `5.26 × 10⁻⁶ m/s`、`5.26 × 10⁻⁴ cm/s`、log₁₀ = `−5.28` |
| 自由空間／布蓋／修正後 | `0.185` / `0.067` / `−0.065` mGal（Δh = 0.6 m 預設） |
| 折射（V₁=400、V₂=1600 m/s、z=8 m） | `i_c = 14.5°`、`x_cross = 20.7 m`；x=30 m 時 t₁=75.0 ms、t₂=57.5 ms（折射波先到） |
| 零常彈簧（m=0.1 kg、k=20 N/m、Δg=1 μGal） | F=0.981 N、x=49.03 mm、Δx=0.0500 nm、1 nm ↔ 20.0 μGal |
| 成績統計 | 加權平均 92.84、已評分 11 / 15、最高 98 分（作業 6） |

---

## 4. 快速開始

1. 用 Chrome 或 Edge **直接雙擊 `final-report/index.html`**（`file://` 即可，不需伺服器、不需網路）。
2. 捲到 Hero 右側播放器按播放；或按「下載 MP4」另存後用任何播放器觀看。
3. 要分享給老師或同學：整個 `final-report/` 資料夾一起壓縮（至少含 `index.html` 與 `assets/`）。
4. 上傳 YouTube／muse.ai 後，把連結填入 `index.html` 的 `REPORT_CONFIG`（見下一節與上傳文件）。

> `index.html` 內作品連結（`REPORT_CONFIG.links`）預設是相對路徑 `../explosion-seismology-web/index.html` 等，**只在本機的專案資料夾配置下有效**；部署到 GitHub Pages 時請改成已部署的完整網址。

---

## 5. 填入 YouTube／muse.ai 連結

打開 `index.html`，找到約第 1332 行起的設定常數（`<script>` 開頭第一步）：

```js
var REPORT_CONFIG = {
  youtubeUrl: "",                       // ← 貼上 https://youtu.be/<影片ID>
  museUrl: "",                          // ← 貼上 https://muse.ai/... 分享連結
  localVideo: "assets/final-report.mp4",
  poster: "assets/poster.jpg",
  srt: "assets/final-report.srt",
  links: {
    explosion: "../explosion-seismology-web/index.html",
    gravity: "../gravity-survey-web/index.html",
    zero: "../zero-spring-web/index.html"
  }
};
```

| 填入的欄位 | 效果 |
|---|---|
| `youtubeUrl` 留空 | Hero 播放器使用本地 MP4，標籤「來源：本地 MP4（尚未填入 YouTube 連結）」 |
| `youtubeUrl` 填入 | 播放器改為 YouTube 嵌入 iframe（`youtube-nocookie.com`），標籤「來源：YouTube 嵌入」，顯示「在 YouTube 觀看 ↗」按鈕，並隱藏 Hero 的「下載 MP4」按鈕；`<video>` 不再載入本地檔（部署 GitHub Pages 時很重要，見上傳文件） |
| `museUrl` 填入 | 顯示「muse.ai 互動頁 ↗」按鈕 |
| `links` 改網址 | 作品卡片的「開啟作品」改連到已部署的 GitHub Pages 網址 |

填入後存檔、重新整理頁面即可（不需要重建影片或重新執行任何腳本）。已用測試副本驗證：填入 `youtubeUrl` 後 iframe 來源為 `https://www.youtube-nocookie.com/embed/<id>?rel=0&modestbranding=1`、徽章改為「來源：YouTube 嵌入」、YouTube 與 muse.ai 按鈕皆正確顯示。

---

## 6. 重新產生（可選）

環境（本機實測）：Windows、Python 3.15、`numpy`、`Pillow`、`matplotlib`、`edge_tts`、`playwright`（`channel="chrome"`）、`imageio_ffmpeg`（自帶含 libx264／AAC／libass／zoompan／loudnorm 的 ffmpeg）。重建旁白需要網路。

在 `final-report\build` 目錄下依序執行（PowerShell 建議用 `cmd /c "... > log.txt 2>&1"` 再開檔看 UTF-8 輸出，避免中文在主控台亂碼）：

```bat
cd final-report\build
python -X utf8 make_stl_fig.py        :: 1. STL 示意圖（改了地形參數才需要）
python -X utf8 make_slides.py         :: 2. 14 張投影片（可加 s04 s09 只重繪指定段）
python -X utf8 make_audio.py          :: 3. edge-tts 旁白 → audio/sNN.wav、manifest.json
python -X utf8 make_video.py          :: 4. 全部：script → audio → cues → video → final
```

- **只改旁白**：改 `content.py` → `make_audio.py`（可加 `--force`）→ `make_video.py`。`make_audio.py` 以「旁白＋語速＋語音」雜湊快取，只重合成有改動的段落。
- **只改切句／字幕樣式**：改 `make_video.py` 開頭的 `MAX_CUE_EM`、`MIN_BREAK_EM`、`COLON_MIN_EM`、`SUB_FONTSIZE`、`SUB_MARGINV` 等 → `python -X utf8 make_video.py --stage cues` → `--stage script` → `--stage final`。
- **只重燒最終 MP4**（已有 `video/base.mp4` 與 `audio/mix.wav`）：`python -X utf8 make_video.py --stage final`。
- **重繪某幾段投影片影片**：`python -X utf8 make_video.py --stage video --only s05,s09`，再跑不帶 `--only` 的 `--stage video` 做 concat，最後 `--stage final`。
- **實測耗時**（16 邏輯核心）：`make_video.py` 的 video 階段 119.5 s（4 個 ffmpeg 並行）、final 階段 205.9 s；audio 階段含兩段式 loudnorm 約 1 分鐘內。

`make_video.py` 的設計重點：

- **時間線**：`start_i = Σ_{j<i}(0.35 + dur_j + 0.25)`，`dur_i = 0.35 + WAV 全長 + 0.25`；段落邊界換算成 24 fps 累積四捨五入幀（`round(end·24) − round(start·24)`），影音精準對齊；旁白置於 `start_i + 0.35 s`。
- **混音**：14 段 48 kHz 單聲道 WAV 貼進同一條時間線（不重疊、無 clipping）→ `loudnorm` 兩段式（量測 → 線性增益＋真峰值限制，目標 I = −15 LUFS、TP = −1.5 dBTP）→ 對齊樣本數後寫出 `audio/mix.wav`。
- **字幕**：WordBoundary 時間邊界對回原文標點索引 → 句末（。；）必切、逗號類（，、：）在足夠寬度或避免超寬時切、英文縮寫對（如 `Pg、Lg`、`GPS、GIS`）不拆、太短的逗號尾句併回前一條 → 每條 `start = 段起點 + 0.35 + 首字邊界 − 0.08`、`end = 段起點 + 0.35 + 末字邊界 + 0.34`，夾在不與下一條重疊且不超過段尾的範圍。
- **影片**：每張投影片先 `scale=3840:2160:flags=lanczos` 再 `zoompan`（輸出 1920×1080），以 4K 座標讓慢速變焦更平順、不露黑邊；母片用 `-crf 13 -preset veryfast` 縮小世代損失，`concat -c copy` 後最終 `-crf 19 -preset medium` 燒錄 ASS 字幕並混入正規化音軌。
- **字幕樣式**：`Microsoft JhengHei` 粗體 46 px、白字、`BorderStyle=3` 深藍黑半透明底框（`#0B1626`，60% 不透明）、`MarginV=60`、`PlayResX/Y=1920/1080`、`WrapStyle=2`（不自動換行；最寬字幕 23 em ≈ 1,058 px，置中不遮左右重要資訊）。libass 直接使用系統的微軟正黑體，無需另附字型。

---

## 7. 內容與科學查核

- **資料基準**：頁面內容、時間軸、作業權重、期限與成績，以 **2026-12-21 檢視的 eeclass 地球物理通論（55106）** 為準（15 項作業列表；已評分 11 項權重 45%、加權平均 92.8444 → 顯示 92.84；未評分／未開放：作業 12（5%）、作業 13（3%）、作業 14（20%）、口頭報告 1（5%））。
- **重力實驗**（12/02，`1202_readings.csv` 與 `1202_station_means.csv`）：15 站次、總時長 5,499 s；原始閉合差 +0.00424 mGal（最後基站讀數減第一次基站讀數）、漂移率 7.7105×10⁻⁷ mGal/s；測點 26 漂移修正後 Δg = −0.183 mGal（原始差值 −0.179 mGal）；以 ρ = 2670 kg/m³ 計，−0.183 mGal ≈ 0.93 m 高度差（每公尺淨修正 0.1959 mGal）。原始檔 6 筆字跡存疑讀數已標示，不另行重算。
- **布蓋修正寫法**：本頁與影片投影片用標準式 `C_BC = 2πGρh`（h 為高程差）；既有 `gravity-survey-web/index.html` 的 `2πGρ·h²` 僅為當時示意，兩者差異已在頁面註解說明。
- **折射震測**（10/07）：`i_c = sin⁻¹(V₁/V₂)`、`x_cross = 2z√((V₂+V₁)/(V₂−V₁))`；V₁ = 400 m/s、V₂ = 1600 m/s、z = 8 m → i_c = 14.48°、x_cross = 20.66 m；x = 30 m 時 t₁ = 75.0 ms、t₂ = 57.48 ms。
- **PGV**：`PGV = 10^(−1.41 log₁₀X + 1.16 M_L − 6.63)`（不計 b·X 項，依梁文宗演講整理）；X = 10 km、M_L = 2.38 → 5.26×10⁻⁶ m/s；距離 ×10 → ×0.039，M_L + 1 → ×14.5。
- **零常彈簧**：m = 0.1 kg、k = 20 N/m、Δg = 1 μGal → F = 0.981 N、x = 49.03 mm、Δx = 0.0500 nm；1 nm ↔ 20 μGal。
- **琉球 STL**（作業 5，92 分）：`ryukyu_stl_pipeline.py` 使用 15″ 全球地形、REGION = [122, 132, 24, 31]、MAX_SAMPLES = 240、PRINT_WIDTH_MM = 200、VERTICAL_EXAGG = 6 → 80,640 頂點、161,276 三角面、約 7.7 MB。**影片與網頁中的 3D 地形圖是程序化示意（非真實 DEM 網格）**，已在圖上標示。
- **AI 舊答案的修正**：作業 13 中 AI 曾回答「背斜是正的、上盤也是正的」；本頁與影片明確標示為過度簡化，改為「重力異常的正負取決於密度對比（與滑移量），不是構造名字」。
- **數值來源**：投影片 `build/make_slides.py` 的 `GRAV`、`GRADED`、`TAIGER` 等表格為手動整理自原始資料／eeclass；網頁互動初始值與投影片數字均已以腳本實測核對（見第 8 節）。

---

## 8. 驗證紀錄

| 檢查 | 結果 |
|---|---|
| `test_page.py`（Playwright／Chrome，1440×900，`file://`） | 主控台與頁面錯誤 **0 個**（修正前有 2 個 `ERR_FILE_NOT_FOUND`，已因 `poster.jpg`、`final-report.mp4` 生成而消失）；PGV、重力、折射、彈簧、成績、時間軸、分頁、篩選、預設、報告模式、Canvas 全部通過 |
| 影片容器／串流（ffmpeg 9.0.2） | `00:04:56.23`、7110 幀、1920×1080、24 fps、H.264 High yuv420p、AAC LC 48 kHz stereo 約 192 kb/s、`faststart` |
| 音量 | mean_volume −15.1 dB、max_volume −1.4 dB；無 clipping；`silencedetect` 只偵測到段落之間的 13 個約 1.5 s 停頓；`blackdetect` 無黑幀 |
| 畫面抽幀目視 | 0:01、0:09、1:03、1:13、1:36、2:45、3:03、3:38、3:52、4:35、4:53、4:56 共 12 幀；字幕位置、字型、換行、隔行掃描均正常，片尾淡出正常 |
| 字幕 | 103 條、時間單調不重疊；每條都在所屬段落內；最寬 23.0 em；最短 1.15 s；最高 7.2 em／秒（平均約 5） |
| 網頁內播放器 | Chrome `file://`：`readyState=4`、`duration=296.232`、`videoWidth=1920`、`videoHeight=1080`、poster 1920×1080 載入成功、可實際播放 |
| 連結回填 | 測試副本填入 `youtubeUrl`／`museUrl`：iframe 來源、徽章文字、「在 YouTube 觀看 ↗」與「muse.ai 互動頁 ↗」皆正確，Hero 的「下載 MP4」按鈕自動隱藏（`display:none`）；留空時以本地 MP4 播放並顯示下載按鈕 |
| 行動版（390×844） | 曾發現 `.talk-grid`／`.lab-grid`／`.stl-grid`／`.score-layout` 的卡片被內容最小寬度撐到 572／497／454／379 px，造成 200 px 橫向溢出；已改為 `grid-template-columns:minmax(0,1fr)` 並加 `min-width:0`。修正後 `document.scrollWidth = 390`、溢出元素 0 個 |
| `--stage cues` 自我檢查 | WordBoundary 與旁白逐字比對 14/14 段一致；輸出不重疊 |

---

## 9. 已知限制與待辦

- **待使用者完成**：上傳 YouTube 與 muse.ai，回報兩個連結；或自行填入 `REPORT_CONFIG`。目前 `youtubeUrl`／`museUrl` 皆為空字串，頁面以本地 MP4 播放。
- **GitHub Pages**：`.github/workflows/pages.yml` 目前只部署 `./zero-spring-web`（本次未修改）。`assets/final-report.mp4` 為 146 MB，**超過 GitHub 單檔 100 MB 限制**，無法直接 push 到一般 GitHub repo；部署網頁時請先填入 `youtubeUrl`（播放器就不載入本地 MP4），或不要把 `assets/final-report.mp4` 放進 repo。詳見上傳文件第 5 節。
- **STL 圖**：影片與網頁的琉球 3D 地形圖為程序化示意；真實 3D 列印幾何以 `ryukyu_stl_pipeline.py` 與作業 5 的 STL 檔為準（本資料夾未附 STL 檔）。
- **旁白為合成語音**：以 edge-tts（微軟 `zh-TW-HsiaoChenNeural`）依作者撰寫的旁白合成，非真人錄音；建議在 YouTube 說明欄揭露（上傳文件已附文字）。
- **muse.ai 介面**：操作文件依一般流程撰寫；若按鈕名稱改版，以畫面實際文字為準，核心是「上傳 MP4（或匯入 YouTube）→ 取得分享連結 → 貼回 `REPORT_CONFIG.museUrl`」。

---

## 10. AI 使用聲明

本報告依作業 14 要求採用 AI 協作並保留對話紀錄，頁面「AI 工作流」章節與投影片 s13 皆如實呈現：

- **使用工具**：Antigravity IDE、OpenCode、Hermes Agent、Obsidian、Hugging Face（Models／Datasets／Spaces）、PyGMT、GitHub Pages、ChatGPT、Gemini。
- **分工**：AI 協助蒐集與整理教材、撰寫網頁與產生器程式、規劃敘事、合成旁白、截取投影片與剪輯合成；**作者負責**決定報告主軸與取捨、提供原始資料與成績截圖、逐項核對數字（重力 CSV、折射公式、PGV 係數、eeclass 成績）、檢查科學敘述（例如布蓋修正與 AI 舊答案的修正），以及最後的上傳與公開發布。
- **三條協作原則**（見網頁與投影片 s13）：先給資料再提問；要求可驗證（公式有出處、數字回到 CSV 或投影片）；保留 AI 對話紀錄。
- **人工查核**：所有對外數字都以原始資料重算或重新讀取 eeclass 後才寫入頁面與影片；AI 生成的舊答案若發現過度簡化，會在頁面上明確標示並更正。

---

## 11. 參考資料

- 陳達毅老師「地球物理期末報告」範例影片（4:30）：<https://youtu.be/s6rblY8D3Yo>
- 梁文宗（2026.11.18）《法醫地震學》、王禹翔（2026.11.25）《走一條沒被定義的路》、羅祐宗（2026.12.09）《重力資料處理與重力探勘》三場演講與其投影片、紀錄。
- 課程教材：《地下有什麼？｜震波探究實驗室》、《折射震測原理與公式推導》、《板塊構造學說》、《閱讀地球 Reading the Earth》、重力探勘教材（`oceanicdayi.github.io/2026_UTaipei_Gravity_Exploration/index.html`）。
- 自製作品：`explosion-seismology-web/index.html`、`gravity-survey-web/index.html`、`zero-spring-web/index.html`、`ryukyu_stl_pipeline.py`。
- eeclass 地球物理通論（55106）課程活動、作業列表與成績（2026-12-21 檢視）。
