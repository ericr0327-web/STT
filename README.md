# STT 2.2 錄音轉逐字稿

**[下載 Windows 安裝檔 STT-Setup-2.2.exe](https://github.com/ericr0327-web/STT/raw/refs/heads/main/STT-Setup-2.2.exe)** · 2.01 MB · 未簽章測試版

Windows 10 / 11 x64。請先儲存逐字稿、關閉舊版，再雙擊安裝。程式會自動開啟，無需安裝 Python。錄音只在本機處理。

## 2.2 進度與效能更新

- 開始辨識後每秒顯示經過時間及程式 CPU 活動。處理第一段時無須等百分比出現才知道程式是否有在運算。CPU 活動僅供參考。
- 台語與台華混說錄音超過 18 秒時，程式會在較安靜處切段，每段完成後更新文字和進度。取消後可儲存已完成的部分。分段與減少重試可能影響斷句與準確度，請對照錄音校對。
- 安裝程式會在 Windows 回報支援 AVX2 時選用最佳化版本。更新時沿用原本的模型，不需先解除安裝。
- 同一時間只執行一個辨識工作，以免多個程式搶用 CPU。若持續沒有進度，請先用短錄音測試，並記下錄音長度、使用語言及工作管理員中 STT.exe 的 CPU 使用率。

## 台語與自動辨識

- 「自動（含台語）」根據開頭約 30 秒選擇整段錄音的模型。Whisper Base 判定英、日或韓語且分數達 0.5 時沿用該語言，其餘交給台語與國語共用的 Breeze 模型。這個模式不會逐句標記台語或國語。
- 「台語／台華混說」直接使用 Breeze，適合台語或台語、國語交錯的錄音。產生的漢字可能改寫成國語，也可能誤解詞意。建議對照原音。
- 純國語可手動選「國語」節省時間，其他語言請選「其他多語自動」使用原版 Whisper 多語偵測。
- 首次使用時依需要下載通用模型約 148 MB、台語模型約 889 MB。可沿用 2.0 的通用模型。下載後即可離線使用。

## 快速測試

1. 按「試用範例」。程式會辨識一段約 11 秒的英文演說。
2. 核對文字中是否出現 “ask not what your country can do for you”。
3. 編輯文字後按「儲存 TXT」，用記事本確認內容。
4. 按「選擇錄音」換成自己的 MP3、M4A 或 WAV，選語言後按「開始辨識」。

支援格式取決於 Windows Media Foundation 解碼器。中文預設轉繁體。自動產生的逐字稿可能有誤，請對照原始錄音校對。

## 來源

- [whisper.cpp 1.7.6 與 JFK 測試錄音](https://github.com/ggml-org/whisper.cpp/tree/v1.7.6)
- [Whisper Base](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-base.bin)

- [Breeze-ASR-26 Q4_0](https://huggingface.co/Ahdaa/kong-tai-gi-ggml)

## 範例實測

[英文範例錄音](demo.wav) · [英文辨識文字](demo.txt)

在 Linux 以相同分流程式和模型測試，三段[台語例句](https://huggingface.co/datasets/sarahwei/Taiwanese-Minnan-Example-Sentences)皆選到 Breeze，英文範例選到英文。台語「頭家」被轉寫為「老闆」。樣本僅供功能驗證，Windows 介面及安裝流程尚待實機測試。

安裝檔 SHA-256 為 `d25ed6a7644fd509a6f9fd41f5757b4c89def30c9eeda68085ec2e8a1c807e74`。
