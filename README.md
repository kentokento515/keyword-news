# キーワードニュース

登録したキーワード（テスラ、SpaceX、イーロン・マスクなど）のニュースを、1時間ごとに自動で集めるアプリです。スマホでもPCでも見られます。

- Googleニュース（日本語・英語）と、登録したサイト（Teslarati、Electrek、Spaceflight Now、sorae）から記事を集めます
- 新着記事はDiscordに通知します
- 毎朝7時ごろ、キーワードごとの「今日のまとめ」をAI（GoogleのGemini）が日本語で作ります
- 既読・お気に入りの管理ができます（この2つは端末ごとに保存されます）
- キーワードやサイトは、アプリの「設定」から追加・削除できます
- **すべて無料**で動きます（GitHub、Googleニュース、Discord、Gemini APIの無料枠）

## しくみ

```
GitHub Actions（1時間ごとに自動実行）
  └ scripts/fetch_news.py がニュースを集める → docs/data/ に保存
      ├ 新着を Discord に通知
      └ 毎朝、Gemini（無料枠）で「今日のまとめ」を作成
GitHub Pages
  └ docs/index.html（アプリの画面）を https://ユーザー名.github.io/keyword-news/ で公開
```

PCを付けっぱなしにしておく必要はありません。すべてGitHub上で動きます。

---

## はじめての設定（20〜30分ほど）

### 1. GitHubのアカウントとリポジトリを作る

1. https://github.com でアカウントを作ります（持っていればそのまま使えます）
2. 右上の「+」→「New repository」を開きます
3. 次のように入力して「Create repository」を押します
   - Repository name: `keyword-news`
   - **Public** を選ぶ（無料でページを公開するために必要です）
   - 「Add a README file」に**チェックを入れる**

> Publicにすると、URLを知っている人はニュースのページとキーワードを見られます。APIキーなどの秘密の情報は見えません。

### 2. ページの公開方法を設定する

リポジトリの「Settings」→ 左の「Pages」→「Build and deployment」の「Source」を **GitHub Actions** にします。

### 3. 秘密の情報（APIキーと通知先）を登録する

「Settings」→ 左の「Secrets and variables」→「Actions」→「New repository secret」で、次の2つを登録します。

| Name | Secret に入れるもの |
|---|---|
| `GEMINI_API_KEY` | Gemini APIのキー（下の「Gemini APIキーの取り方」を参照） |
| `DISCORD_WEBHOOK_URL` | DiscordのウェブフックURL（下の「Discordの通知先の作り方」を参照） |

どちらかを登録しなくても動きます（その機能だけが止まります）。

#### Gemini APIキーの取り方（無料）
1. https://aistudio.google.com/ をGoogleアカウントで開きます（利用は18歳以上が条件です）
2. 画面の「Get API key」（APIキーを取得）→「Create API key」でキーを作ります
3. 表示されたキーをコピーして、上の `GEMINI_API_KEY` に登録します

> **お支払い情報（Billing）は登録しないでください。** 登録すると有料での利用に切り替わり、料金がかかることがあります。登録しなければ無料枠のまま使えます。
>
> 無料枠では、送った内容がGoogleのサービス改善に使われ、人が目を通すことがあります。このアプリが送るのは公開ニュースの見出しだけですが、キーワードに個人的な情報は入れないでください。

#### Discordの通知先の作り方
1. Discordで通知を受け取りたいサーバーのチャンネル（自分用のサーバーがおすすめ）の歯車マーク「チャンネルの編集」を開きます
2. 「連携サービス」→「ウェブフック」→「新しいウェブフック」
3. 「ウェブフックURLをコピー」を押します

### 4. ファイルをアップロードする

1. リポジトリのトップで「Add file」→「Upload files」を開きます
2. このフォルダ（`keyword-news`）の**中身**（`.github`、`docs`、`scripts`、`README.md`）をまとめてドラッグ＆ドロップします
3. 下の「Commit changes」を押します
4. アップロード後、リポジトリに `.github/workflows/fetch-news.yml` があることを確認します
   - **ない場合**：「Add file」→「Create new file」で、名前の欄に `.github/workflows/fetch-news.yml` と入力し、パソコンの同じファイルの中身を貼り付けて「Commit changes」を押します

### 5. 最初の取得を確認する

1. 「Actions」タブを開きます（確認が出たら「I understand…enable them」を押します）
2. 「ニュース取得」が実行中（黄色）→ 完了（緑）になるのを待ちます（2〜3分）
   - 動いていなければ、左の「ニュース取得」→ 右の「Run workflow」で手動実行できます
3. https://（ユーザー名）.github.io/keyword-news/ を開くと、ニュースが表示されます

> 1回目は通知を送りません（大量に届かないようにするため）。2回目以降、新着があるとDiscordに届きます。

### 6. スマホのホーム画面に追加する

- **iPhone**：Safariで上のURLを開く →「共有」→「ホーム画面に追加」
- **Android**：Chromeで開く → 右上のメニュー →「ホーム画面に追加」

---

## アプリからキーワードを編集する（任意）

アプリの「設定」でキーワードやサイトを追加・削除し、「GitHubに保存」を押すと反映されます。「更新」ボタンで、すぐに集め直すこともできます。どちらにも、GitHubのトークンが1回だけ必要です。

1. https://github.com/settings/personal-access-tokens/new を開きます
2. 次のように設定して「Generate token」を押します
   - Token name：`keyword-news`（何でも可）
   - Expiration：好きな期限（最長1年）
   - Repository access：**Only select repositories** → `keyword-news`
   - Permissions → Repository permissions：**Contents** と **Actions** を **Read and write**
3. 表示されたトークン（`github_pat_…`）をコピーし、アプリの「設定」→「トークン」に貼り付けます

トークンはその端末のブラウザにだけ保存されます。スマホとPCの両方で編集したいときは、それぞれで入力してください。

トークンを使わない場合は、GitHubで `docs/config.json` を直接編集しても同じことができます。

---

## 細かい設定（docs/config.json）

| 項目 | 意味 |
|---|---|
| `keywords` | キーワードの一覧。`ja`（日本語の検索語）と `en`（英語の検索語）で検索します。`"A OR B"` でどちらかを含む記事を探します |
| `keywords[].match` | 登録サイトの記事を拾うときに、追加で探す言葉（例：`"Musk"`） |
| `sites` | 必ずチェックするサイトのRSS |
| `exclude` | タイトルにこの言葉を含む記事は除外します（株価ページなど） |
| `settings.digestHourJST` | 「今日のまとめ」を作る時刻（日本時間、初期値は7時） |
| `settings.keepDays` | 記事を残しておく日数（初期値は7日） |
| `settings.model` | まとめに使うGeminiのモデル（初期値は `gemini-3.5-flash-lite`） |

### 料金

**0円です。** まとめは1日1回、キーワードごとに1回だけAIを呼び出すので（3キーワードなら1日3回）、Gemini APIの無料枠に十分収まります。GitHub（公開リポジトリ）、Googleニュース、Discordも無料です。

`settings.model` は初期値のままにしておくのがおすすめです。ほかのモデル（`gemini-3.6-flash` など）には、無料で使える期間が決まっているもの（2026年12月31日まで）があります。

---

## うまく動かないとき

- **ページが表示されない**：手順2（Pagesの設定）を確認し、「Actions」で「ニュース取得」を手動実行してください
- **「Actions」が赤い（失敗）**：失敗した実行を開くと、どこで止まったかが日本語で表示されます
- **まとめが作られない**：`GEMINI_API_KEY` が登録されているか確認してください。「Actions」の実行記録に「Gemini APIを使えませんでした」と出ていればキーかモデル名の誤り、「無料枠の上限」と出ていれば次の時間に自動でやり直します
- **自動の取得が止まった**：「Actions」→「ニュース取得」に「This scheduled workflow is disabled」と出ていたら「Enable workflow」を押してください
- **時刻が少しずれる**：GitHubの自動実行は混雑時に数分〜十数分遅れることがあります
