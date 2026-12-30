# AudioDAQ-C-Package-Unit

在 Linux 上用 ALSA 同時從兩個音效裝置錄音，把取樣值分段存成 CSV 的 C++ 命令列程式。

如果同時需要 NI-DAQmx 採集，請改用 [DAQ-Utility](https://github.com/JW-Albert/DAQ-Utility)。它使用同一份 `AudioDAQ` 類別，並改為每收到一塊資料就寫檔。

## 驗證狀態

- 開發環境為 Debian 12。
- 音效裝置實機：尚未驗證，repo 內沒有測試紀錄。
- 沒有模擬模式。兩個裝置都要存在，缺少任一個時程式會直接終止。

## 快速開始

需要 `g++`（支援 C++17）、`make` 與 ALSA 開發套件：

```bash
sudo apt install g++ make libasound2-dev
git clone https://github.com/JW-Albert/AudioDAQ-C-Package-Unit.git
cd AudioDAQ-C-Package-Unit
make
./main
```

啟動後終端會持續印出兩個裝置的 `Program Count`，並在 `output/AudioDAQ_1/` 與 `output/AudioDAQ_2/` 產生 CSV。按 `Ctrl+C` 結束。請在專案根目錄執行，並保留 `output/` 的子目錄，程式不會自動建立。

無法開啟裝置時，請看 [ALSA 設定](docs/alsa-setup.md)。

## 設定

| 檔案 | 欄位 | 說明 |
|---|---|---|
| `API/AudioDAQ_1.ini`、`API/AudioDAQ_2.ini` | `device` | 裝置在偵測清單中的編號，從 0 開始 |
| 同上 | `sampleRate` | 要求的取樣率，單位 Hz。實際值由 ALSA 決定，啟動時會印出 |
| `API/Master.ini` | `second` | 每個 CSV 包含幾塊資料，每塊約 1 秒 |

有兩個工具可以產生這些檔案，都必須在自己的目錄內執行：

```bash
cd AudioDAQ_ini_Maker
make
./main
```

`AudioDAQ_ini_Maker` 會列出裝置，並詢問編號與取樣率。主程式固定使用兩個裝置，所以要選兩次，再輸入 `q`。編號只接受一位數，兩個裝置會套用相同的取樣率。

`Master_ini_Maker` 的用法相同，用來設定 `second`。

## 輸出格式

- 檔名為 `YYYY_MM_DD_HH_MM_SS_mmm.csv`，時間是寫檔時間。
- 每列一個取樣值，範圍為 -32768 到 32767（16 位元、單聲道）。
- 沒有標題列，也沒有時間戳。

## 架構

```mermaid
flowchart LR
    A1["音效裝置 1"] --> T1["擷取執行緒 1"]
    A2["音效裝置 2"] --> T2["擷取執行緒 2"]
    T1 --> M["主迴圈<br/>累積 N 塊"]
    T2 --> M
    M --> C1["output/AudioDAQ_1/"]
    M --> C2["output/AudioDAQ_2/"]
```

## 關鍵設計決策

- **每個裝置一條擷取執行緒。** 讀取會等待裝置，分開後兩個裝置不會互相拖慢。代價是兩者沒有共同時脈，不能當成同步資料。
- **每次讀取約 1 秒。** 減少讀取次數與寫檔判斷，代價是約 1 秒的延遲。
- **裝置編號放在 INI。** 換裝置不必重新編譯，代價是音效卡順序改變後，編號可能指到別的裝置。

## 限制

- 資料累積到 `second` 塊才寫檔。按 `Ctrl+C` 時，尚未寫出的資料會遺失。
- 擷取執行緒與主迴圈共用緩衝區但沒有鎖，可能漏塊或讀到不完整的資料。
- 發生 overrun 時會印出訊息，但 CSV 內沒有標記遺失的位置。
- 主迴圈沒有等待，會持續占用一個 CPU 核心。

## 授權

本 repo 目前沒有 `LICENSE` 檔案。`include/iniReader/` 是 [inih](https://github.com/benhoyt/inih)，採 BSD-3-Clause，Copyright (C) 2009-2020 Ben Hoyt。
