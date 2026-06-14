# TeachFlow AI Interactive V4
互動學習平台：QR Code 加入課程、教師端即時統計、學員端作答、小組排行榜、AI活動生成。

## 部署到 Vercel
1. 將本資料夾上傳到 GitHub。
2. Vercel Import 專案。
3. 設定 Environment Variables：

OPENAI_API_KEY=你的 OpenAI API Key
OPENAI_MODEL=gpt-4.1-mini

## 多人同步資料庫設定（建議）
此版若未設定 KV，會用暫存記憶體，適合測試；多人跨裝置穩定使用請加 Upstash Redis 或 Vercel KV：

KV_REST_API_URL=你的 KV REST URL
KV_REST_API_TOKEN=你的 KV Token

或：
UPSTASH_REDIS_REST_URL=你的 Upstash REST URL
UPSTASH_REDIS_REST_TOKEN=你的 Upstash REST Token

## 注意
臨床案例需去識別化；AI輸出需由臨床教師審核。
