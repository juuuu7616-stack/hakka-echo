# 客聲留存 Hakka Echo

AI 程式設計課堂作品：以客語家庭故事為核心的錄音保存及互動學習平台。

## 功能
- 新增、搜尋、分類、編輯與刪除故事；示範故事標示為虛構。
- 使用瀏覽器錄音、上傳音檔、播放及下載原聲。
- 填寫及校正客語逐字稿；以 Python Flask 內建詞庫擷取符合的客語詞彙並產生選擇題。
- IndexedDB 本機保存文字與錄音。JSON 文字備份不包含音檔。
- 不需帳號、外部 API 金鑰或付費資料庫。此版本沒有 AI 語音辨識，詞卡產生是規則式文字比對；客語應由熟悉客語的人校訂。

## 在 Colab 或電腦測試
`pip install -r requirements.txt`，接著 `python app.py`。Notebook 內有建檔與測試步驟。

## Vercel
將此 repository 匯入 Vercel，Framework 選 Flask（或自動偵測），Root 調整為 repository 根目錄。不需要額外 build command。Vercel 的 Python runtime 會偵測 app.py 的 Flask app。

## 隱私
故事與錄音保存在瀏覽器，不跨裝置同步。產生詞卡時只有逐字稿送往 Flask API 並即時處理，不寫入伺服器。錄音前取得家人同意；不要輸入身分證等敏感內容。刪除瀏覽器資料可能造成遺失，請定期匯出。
