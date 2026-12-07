Bingo Bingo ver6.3.2（Render 專用伺服器端穩定版）
====================================================

版本重點
--------
1. Render 後端統一負責資料擷取與分析，不再使用前端瀏覽器直連台彩 API，避免依賴瀏覽器 CORS。
2. 官方 API 請求加入 3 次有限重試；對連線錯誤及 HTTP 429/500/502/503/504 使用退避等待。
3. HTTP 403/401 不重複無效請求，直接啟用伺服器端備援資料源（如有設定 Token）。
4. 備援資料源透過環境變數 BINGO_PROVIDER_TOKEN 設定，不將 Token 寫死於程式或前端。
5. 最近成功的 10 期資料保存在 Flask worker 記憶體中，官方及備援短暫失敗時可回傳快取資料；預設快取 180 秒。
6. 不使用虛構資料補期；若官方與備援皆不可用且沒有快取，會顯示明確錯誤。
7. 保留近10期、10×8格局、橫列／直行／斜線分析及候選20號功能。

資料來源
--------
主要來源：台灣彩券官方 API
LatestBingoResult / BingoResult
https://api.taiwanlottery.com/TLCAPIWeB/Lottery/

可選伺服器端備援 API（第三方，需自行申請 Token；非台彩官方）：
https://8828355.com/lottery-api/twbingo

備援 API 說明的 rows、t=twbingo、p=json 參數及 Expect/Opencode/Opentime 欄位作為解析依據。
若您未設定備援 Token，程式仍會使用官方 API、重試與短期快取，但遇到官方持續 403 且無快取時，無法保證取得新資料。

Render 部署
-----------
方法 A：手動部署
Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app

方法 B：使用 render.yaml Blueprint
在 Render 選擇 New → Blueprint，連接專案 GitHub Repo，依 render.yaml 建立服務。

Render Dashboard → Web Service → Environment 可設定：
BINGO_PROVIDER_TOKEN = 您申請的第三方賓果 API Token（選填；作為官方 API 被拒時的伺服器端備援）
BINGO_CACHE_SECONDS = 180（選填，成功資料快取秒數）

驗證
----
/api/health：回傳 version=6.3.2
/api/data：成功時 ok=true、sample_size=10、draws 10 筆、prediction 20 筆

功能
----
- 最近10期 10×8 號碼格
- 橫列8條、直行10條、左右斜線趨勢
- 線型活躍度排行
- 近期頻率加權及線型訊號綜合排序20個候選號碼

注意
----
賓果賓果每期開獎為隨機事件。歷史線型分析只描述過去資料，不保證提升下一期的客觀中獎機率。
官方 API 是官網使用的資料介面，非有版本承諾的公開開發者 API；第三方備援亦可能變更、限流或收費。資料以台灣彩券官方公告為準。

本機啟動
--------
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
開啟 http://127.0.0.1:10000

測試
----
pip install -r requirements.txt
pytest -q
