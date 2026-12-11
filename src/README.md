# src

此目錄放置可重複使用的 Python 程式碼。建議逐步整理為：

- `data/`：讀取、驗證、標準化行情資料。
- `indicators/`：EMA、Donchian、ADX 等指標。
- `signals/`：A/B/C 策略訊號。
- `backtest/`：成交模擬、成本、持倉與績效計算。

在 Colab 中驗證過的程式，確認輸入、輸出與測試方式後，再逐步移入此處。不要一次性大規模搬移尚未驗證的程式碼。
