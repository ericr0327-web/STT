# STT 2.0 錄音轉逐字稿

Windows 10 / 11 x64 測試版。安裝後自動開啟，不需要 Python。錄音只在本機處理。

初次使用精簡版請連網下載 Whisper Base 多語模型（約 148 MB）。下載後可以離線辨識。

## 快速測試

1. 按「試用範例」。程式會辨識一段約 11 秒的英文演說。
2. 核對文字中是否出現 “ask not what your country can do for you”。
3. 編輯文字後按「儲存 TXT」，用記事本確認內容。
4. 按「選擇錄音」換成自己的 MP3、M4A 或 WAV，選語言後按「開始辨識」。

支援格式取決於 Windows Media Foundation 解碼器。中文預設轉繁體。自動產生的逐字稿可能有誤，請對照原始錄音校對。

## 來源

- [whisper.cpp 1.7.6 與 JFK 測試錄音](https://github.com/ggml-org/whisper.cpp/tree/v1.7.6)
- [Whisper Base](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-base.bin)
