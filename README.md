# app-security-check (アプリ丸ごと脆弱性診断)

自分で作ったWebアプリのコードを全部読み、弱点と直し方を日本語で報告するスキルです。Claude Code と Codex で使えます。

## 入れ方

`app-security-check` フォルダを、中身ごと次の場所に置きます。`skills` フォルダが無ければ作ります。

| | Mac | Windows |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `C:\Users\<自分の名前>\.claude\skills\` |
| Codex | `~/.agents/skills/` | `C:\Users\<自分の名前>\.agents\skills\` |

Claude Code か Codex に「ダウンロードした app-security-check.zip を開いて、自分用のスキルに入れて」と頼んでもかまいません。入れたら開き直します。

Codex の置き場所は[公式の説明](https://learn.chatgpt.com/docs/build-skills.md)にもとづきます。Windows の場所は、公式の `$HOME/.agents/skills` を Windows の書き方に直したものです。

## 使い方

1. 自分のアプリのフォルダで Claude Code か Codex を開く
2. スキルを呼び出す
   - Claude Code: `/app-security-check` と入力する
   - Codex: `$app-security-check` と入力する (`/skills` から選んでもよい)
3. 質問に答える。初めてなら「お試し」を選ぶ
4. 報告を読み、「1件目を直して」のように頼む

### Codex で使うとき

- 公式ページの今の内容を読ませるには、`codex --search` で起動します。標準の設定では、OpenAI が保存している検索結果を使います。
- 報告をアプリのフォルダの外に保存するので、途中で書き込みの許可を求められます。保存先が `security-reports` なら許可します。

どちらも[公式の説明](https://learn.chatgpt.com/docs/agent-approvals-security.md)にもとづきます。

## 診断の内容

診断の始めに、使っているサービス (Supabase、Stripe など) をコードから調べ、確認項目をそのアプリに合わせて作ります。公式の説明書は、よく使うサービスのURLを `references/official-docs.md` に入れてあり、そこを開いて読みます。一覧に無いものはネットで検索しますが、送るのはサービス名と機能の名前だけです。

## もっと確かめたい人へ

見つかった弱点が本当に起きるかを、**外部と通信できない Docker コンテナの中**でアプリを動かして確かめられます。しなくても、直してかまいません。

1. [Docker Desktop](https://docs.docker.com/get-docker/desktop/) を入れて起動する
2. 診断のあとで「報告の弱点を、隔離した環境で動かして確かめて」と頼む

アプリの写しを、偽の鍵とテスト用のデータで動かすので、本番のデータには届きません。小さいアプリでも5〜10分ほどかかり、イメージのダウンロードに2GBほどの空きが要ります。

## 報告の保存先

報告は `security-reports` フォルダ (自分のホームの中) に保存されます。弱点の一覧なので、公開したり、アプリのフォルダに入れたりしないでください。

## 知っておくこと

- 診断するのは、自分のアプリか、許可を得たアプリだけです。
- 診断はコードを読むだけです。アプリを動かさず、コードを変えず、公開中のサイトには何も送りません。
- 1回で全部の弱点は見つかりません。「見つからなかった」は「安全」ではありません。
- Supabase などの管理画面の設定は、コードからは見えません。報告の「管理画面で確かめる設定」を自分で確かめてください。
- 途中で、AIの安全機能が診断を止めることがあります。自分のアプリの確認でも起こります。
- アプリが大きいほど、時間と使用量が増えます。お金や個人情報を本格的に扱うなら、専門家の診断も受けてください。

## 元にしたもの

Cloudflare の [security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT License) を短くして作り直したものです。元のライセンスは `LICENSE-cloudflare.txt` にあります。見る項目の番号は [OWASP ASVS 5.0](https://github.com/OWASP/ASVS) のレベル1です。Cloudflare と OWASP の公式の製品ではありません。
