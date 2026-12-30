# ALSA 設定

適用於 Debian 12。回到 [README](../README.md)。

## 安裝開發套件

`libasound2-dev` 包含編譯所需的標頭檔與函式庫：

```bash
sudo apt update
sudo apt install libasound2-dev
```

## 設定裝置權限

一般使用者要在 `audio` 群組中，才能存取 `/dev/snd/` 下的裝置。

1. 將目前使用者加入群組：

   ```bash
   sudo usermod -aG audio $USER
   ```

2. 登出後重新登入，SSH 連線也要重新連線。
3. 確認輸出包含 `audio`：

   ```bash
   groups
   ```

## 確認錄音裝置

程式開啟的是錄音裝置，用 `arecord` 列出（由 `alsa-utils` 套件提供）：

```bash
arecord -l
```

程式從 `hw:0` 開始依序偵測音效卡，遇到第一個不存在的編號就停止。只能播放的音效卡也會出現在程式的清單中，但無法用來錄音。

## 常見錯誤

| 訊息 | 原因 |
|---|---|
| `Invalid device selection.` | INI 中的 `device` 超出偵測到的裝置數量 |
| `Unable to open audio device` | 沒有權限、裝置被占用，或裝置不支援錄音 |
| `Capture overrun! Audio data lost.` | 讀取太慢，部分音訊已遺失 |

## 參考資料

- [ALSA 官方網站](https://www.alsa-project.org/)
