<img src="https://raw.githubusercontent.com/YORROY123/pir-234-releases/main/pir_icon.png" width="72" align="left" style="margin-right:12px">

# PIR-234L-E 桌面控制台 — 下載

ICP DAS **PIR-234L-E**(4 路 PIR 人體存在偵測 + 溫濕度 + 2 路繼電器,Modbus TCP)的 Windows 桌面測試控制台。

<br clear="left">

## 下載

👉 **[前往 Releases 下載最新版 `PIR-234L-E.exe`](../../releases/latest)**

- **免安裝 Python** — 下載後直接雙擊執行(Windows x64)。
- 用法:雙擊,或命令列 `PIR-234L-E.exe [host] [unit]`(預設 `192.168.255.1` unit `1`)。

## 功能

- **監控 / 控制**:即時 4 路 PIR + 總狀態、溫度 / 濕度 / 露點、2 路繼電器 DO;啟用感測頭、DO 來源、亮燈延遲、蜂鳴器、CSV 紀錄、軟體重開機。
- **多台監控**:一鍵掃描加入或手動輸入 `ip:port`,每台 1 秒輪詢、批次命令平行送出。
- **搜尋 / 網路**:eSearch UDP 廣播列出網路上 ICP DAS 裝置,可直接改 IP / 遮罩 / 閘道並寫入 flash。

## 說明

本 repo 僅提供打包好的執行檔下載,原始碼不公開。
