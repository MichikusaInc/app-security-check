# 公式ページの一覧

2026-12-26 に全部のページを開き、内容を確かめた。**手順2で、使っているサービスの行を開いて読む。** ここの「見ること」は、どこを読むかの目印。診断の根拠には、開いた本文を使う (説明書は変わるため)。

開けない、または内容が違うときは、公式のドメインに絞って検索し直す。一覧に無いサービスも、同じように検索して開く。

## DB・ログイン

| サービス | 使っていたら開くページ | 見ること |
| --- | --- | --- |
| Supabase (DB) | https://supabase.com/docs/guides/database/postgres/row-level-security | RLS、表への許可 (`anon`・`authenticated`)、操作ごとの方針、ビュー |
| Supabase (鍵) | https://supabase.com/docs/guides/api/api-keys | 画面に出してよい鍵 (publishable) と、いけない鍵 (secret) |
| Supabase (Storage) | https://supabase.com/docs/guides/storage/security/access-control | 公開の置き場は、パスを知る人なら誰でも開ける |
| Supabase (公開前) | https://supabase.com/docs/guides/deployment/going-into-prod | 公開前の確認の一覧 |
| Firebase (ルール) | https://firebase.google.com/docs/rules/insecure-rules | 誰でも読み書きできるルールの例と直し方 |
| Firebase (全体) | https://firebase.google.com/support/guides/security-checklist | APIキーの制限、サービスアカウントの鍵 |
| Firebase Auth (自分のサーバーで確認) | https://firebase.google.com/docs/auth/admin/verify-id-tokens | IDトークンをサーバーで検証しているか |
| Clerk (本番) | https://clerk.com/docs/guides/development/deployment/production | `authorizedParties`、本番の鍵 |
| Clerk (通知) | https://clerk.com/docs/guides/development/webhooks/syncing | 通知の署名の確認 (`verifyWebhook`) |
| Auth.js (NextAuth) | https://authjs.dev/getting-started/session-management/protecting | 入口の共通処理だけに頼らず、データの近くでも確かめる |

## 決済

| サービス | 使っていたら開くページ | 見ること |
| --- | --- | --- |
| Stripe (通知) | https://docs.stripe.com/webhooks/signature | 署名の確認、同じ通知が2回来たとき |
| Stripe (買い切り) | https://docs.stripe.com/checkout/fulfillment.md?ui=full-page | 戻り先の画面だけに頼らない、1回だけ渡す |
| Stripe (月額) | https://docs.stripe.com/billing/subscriptions/webhooks | 解約 (`customer.subscription.deleted`) や支払い失敗のあと、利用を止める |
| Stripe (鍵) | https://docs.stripe.com/keys-best-practices | 鍵の置き場所と権限 |
| Polar (通知) | https://polar.sh/docs/integrate/webhooks/delivery | 署名の確認 |
| Polar (解約) | https://polar.sh/docs/integrate/webhooks/events | `subscription.canceled` は解約の予約、`subscription.revoked` が利用の終わり |

## 公開先・置き場

| サービス | 使っていたら開くページ | 見ること |
| --- | --- | --- |
| Next.js | https://nextjs.org/docs/app/guides/data-security | Server Actions は直接呼べる。中でログインと持ち主を確かめる |
| Vercel (プレビュー) | https://vercel.com/docs/deployment-protection | プレビューを誰が開けるか |
| Vercel (環境変数) | https://vercel.com/docs/environment-variables/sensitive-environment-variables | Secret と Config の違い、本番と別の値にする設定 |
| Cloudflare Workers (秘密) | https://developers.cloudflare.com/workers/configuration/secrets/ | 秘密を `vars` に書かない |
| Cloudflare Workers (プレビュー) | https://developers.cloudflare.com/workers/configuration/previews/ | 有効にすると誰でも開ける |
| Cloudflare R2 | https://developers.cloudflare.com/r2/buckets/public-buckets/ | 既定は非公開。`r2.dev` や独自ドメインで公開していないか |
| Netlify (環境変数) | https://docs.netlify.com/build/environment-variables/secrets-controller/ | 秘密の印を付ける |

## 通知・メール・AI

| サービス | 使っていたら開くページ | 見ること |
| --- | --- | --- |
| LINE Messaging API | https://developers.line.biz/ja/docs/messaging-api/verify-webhook-signature/ | `x-line-signature` の確認 (日本語) |
| Resend (通知) | https://resend.com/docs/dashboard/webhooks/verify-webhooks-requests | 署名の確認 |
| OpenAI API | https://developers.openai.com/api/docs/guides/production-best-practices | 鍵の管理、費用の上限 (知らせるだけの設定と、止める設定は別) |
| Claude API | https://support.claude.com/en/articles/9767949-api-key-best-practices-keeping-your-keys-safe-and-secure | 鍵の置き場所と入れ替え |
| Gemini API | https://ai.google.dev/gemini-api/docs/api-key | 鍵を画面側に置かない |
