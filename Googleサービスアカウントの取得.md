## 1 Google Calendar API の有効化

1. [Google Cloud Console](https://console.cloud.google.com/) にログインし、利用するプロジェクトを新規作成します(プロジェクト名は任意のもの、親リソースは「組織なし」で問題ない)。
2. 左上メニュー（≡）から「API とサービス」→「ライブラリ」を開きます。
3. 検索欄に `Google Calendar API` と入力して選択し「有効にする」をクリックします（すでに「管理」と表示されていれば有効化済みです）。

## 2 サービスアカウントの作成

1. 左上メニュー（≡）から「IAM と管理」→「サービスアカウント」を開きます。
2. 上部の「＋ サービスアカウントを作成」をクリックします。
3. サービスアカウント名（例: `slack-calendar-bot`）を入力し、「作成して続行」をクリックします。
4. 「ロールを選択」「プリンシパルに権限を付与」のステップは、何も設定せずそのまま「完了」をクリックします。

## 3 JSON 秘密鍵のダウンロードと値の取り出し

1. サービスアカウント一覧から、作成したメールアドレス（例: `slack-calendar-bot@your-project-id.iam.gserviceaccount.com`）をクリックします。
2. 上部の「鍵」タブを開きます。
3. 「鍵を追加」→「新しい鍵を作成」をクリックします。
4. キーのタイプで「JSON」を選択して「作成」をクリックすると、`.json` ファイルがダウンロードされます。
5. ダウンロードした `.json` ファイルを開き、以下の2項目を取り出します。

```json
{
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\nMIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC...\n-----END PRIVATE KEY-----\n",
  "client_email": "slack-calendar-bot@your-project-id.iam.gserviceaccount.com"
}
```

| JSON 内の項目 | 設定先の環境変数名 | 設定時の注意点 |
| :--- | :--- | :--- |
| **`client_email`** | `GOOGLE_SERVICE_ACCOUNT_EMAIL` | 前後の `"` を外して設定 |
| **`private_key`** | `GOOGLE_PRIVATE_KEY` | **改行を `\n` のまま 1 行**で設定。<br>・`.env` ファイル形式（`Add from .env` 含む）では `"..."` で囲む<br>・Render の Environment 画面へ 1 項目ずつ手動入力する場合は **前後の `"` を外して** 貼り付ける |

> [!TIP]
> 本アプリの `lib/google-calendar.js` 側で `\n` を実際の改行コードへ自動復元するため、手動で複数行に展開する必要はありません。

### 2.4 Google カレンダー側の共有設定

サービスアカウントを作成しただけではどのカレンダーにもアクセスできません。連携したい Google カレンダーごとに以下を設定します。

1. [Google カレンダー](https://calendar.google.com/) で対象カレンダーの **「設定と共有」** を開きます。
2. **「特定のユーザーやグループと共有する」→「＋ ユーザーやグループを追加」** をクリックします。
3. `GOOGLE_SERVICE_ACCOUNT_EMAIL` のアドレスを入力し、権限を **「予定の変更」** にして送信します。
4. 同画面の **「カレンダーの統合」** にある **カレンダー ID**（例: `xxxx@group.calendar.google.com`）を控え、Slack の Bot ホームタブから登録します。