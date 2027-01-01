# スマホを盗まれた直後にやるべきこと：SIM停止・決済凍結・警察届出の30分チェックリスト

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

> スマホを失くした／盗まれた直後の30分で、被害の大きさはほぼ決まります。まずSIMを止め、次にお金を止め、最後に警察へ。下記の番号は中国本土のものです。

**言語**：[中文](README.md) ｜ [English](README.en.md) ｜ [日本語](README.ja.md) ｜ [한국어](README.ko.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 結論から

大事なのは端末そのものではなく、**中に入っているSIMカード**です。SIMが生きているとSMS認証コードを受け取れてしまい、決済アプリ・銀行・SNSにログインできてしまいます。

したがって順番は **SIM停止 → 決済・口座凍結 → 警察への届出**。

| 順番 | 時間 | やること | 連絡先 |
| --- | --- | --- | --- |
| 1 | 0〜5分 | 携帯番号の利用停止 | 10086 / 10010 / 10000 / 10099 |
| 2 | 5〜15分 | Alipay・WeChat Pay・銀行カードの凍結 | 95188 / 95017 / 各行 |
| 3 | 15〜30分 | 警察へ届出、受理票を受け取る | 110 |

## 1. 携帯番号を止める（最優先）

他人のスマホから通信キャリアのサポートへ電話し、「端末を盗まれ、SIMが他人の手にある」と伝えて**緊急停止（利用停止）**を依頼します。

- 中国移動 `10086`｜中国聯通 `10010`｜中国電信 `10000`｜中国広電 `10099`
- サービスパスワードが不明でも、**身分証番号＋氏名＋最近の通話履歴**で本人確認できれば停止できます
- その後、**身分証原本**を持って営業店でSIMを再発行すると、旧SIMは即無効になります

> なぜ最優先か：ほとんどのアプリの「パスワード再設定」「新しい端末でのログイン」はSMS認証に依存しています。SIMを止めれば、盗まれた端末はただの箱になります。

## 2. 決済と銀行カードを凍結する

- Alipay `95188`｜WeChat Pay `95017`｜UnionPay 雲閃付 `95516`
- 各行に電話し、パスワード変更ではなく**カードの一時凍結／紛失届**を依頼する
- 少額決済のパスワード省略設定や自動引き落としも同時に止める

> よくある抜け穴：ログインパスワードだけ変えて「クイック決済」の経路を開けたままにすると、少額の不正利用が続きます。

## 3. 警察に届け出る

`110` に電話するか最寄りの派出所へ行き、「盗まれた」と明確に伝えて**受理票（届出の書面）**をもらいます。

- 準備するもの：機種名、IMEI（箱や購入領収書に記載）、被盗の日時と場所
- 位置情報のスクリーンショットや防犯カメラの場所が分かれば伝える
- 受理票は保管しておく（SIM再発行、保険請求、アカウント申請で求められます）

## 4. 当日中にやること

1. **SIM再発行**：身分証原本を持参
2. **遠隔ロック**：Xiaomi（`i.mi.com`）、Huawei、Apple「探す」で紛失モード、必要なら遠隔消去
3. **メールのパスワードを最優先で変更**：メールは全アカウントの合鍵
4. **WeChat / QQのパスワード変更**とログイン端末の整理
5. **家族・同僚に連絡**：「自分名義で金を借りる／認証コードを聞く」連絡はすべて偽物
6. **登録電話番号の洗い出し**：SNS、通販、行政、社内システムを新しい番号へ

---

## 電話番号早見表

| 種別 | 窓口 | 番号 |
| --- | --- | --- |
| 通信 | 中国移動 | 10086 |
| 通信 | 中国聯通 | 10010 |
| 通信 | 中国電信 | 10000 |
| 通信 | 中国広電 | 10099 |
| 決済 | Alipay | 95188 |
| 決済 | WeChat Pay | 95017 |
| 決済 | 雲閃付 | 95516 |
| 銀行 | 工商銀行 | 95588 |
| 銀行 | 農業銀行 | 95599 |
| 銀行 | 中国銀行 | 95566 |
| 銀行 | 建設銀行 | 95533 |
| 銀行 | 交通銀行 | 95559 |
| 銀行 | 招商銀行 | 95555 |
| 銀行 | 郵政儲蓄銀行 | 95580 |
| 銀行 | 興業銀行 | 95561 |
| 銀行 | 民生銀行 | 95568 |
| 銀行 | 平安銀行 | 95511 |
| 銀行 | 光大銀行 | 95595 |
| 銀行 | 広発銀行 | 95508 |
| 警察 | 緊急通報 | 110 |
| 詐欺対策 | 国家反詐専線 | 96110 |
| 警察 | SMS通報 | 12110 |

## やってはいけないこと

- **SNSで真っ先に報告しない**：アカウントが無人だと知らせることになり、行動予定も晒します
- **自分の番号に何度も電話しない**：相手はすぐ電源を切り、SIMを抜いて初期化します
- **「有料で位置を特定して取り戻す」業者を信じない**：正規の手段は通信会社・警察・メーカーのクラウドのみ
- **「お使いの端末でログインがありました」メールのリンクを開かない**：フィッシングです
- **パスワードを1つ変えて安心しない**：使い回したパスワードはすべて漏えい扱い、とくにメール
- **SIM再発行で終わりにしない**：登録番号、見知らぬ友だち、新しいログイン端末を確認する

## 平時に3分でできる備え

1. **IMEIを控える**：`*#06#`
2. **「端末を探す」を有効化**：遠隔位置確認・紛失モード・遠隔消去
3. **SIM PINを設定**：設定 → セキュリティ → SIMカードロック
4. **少額決済のパスワード省略を解除**し、銀行アプリ専用のパスコードを設定

## 注意

一般的な緊急時参考情報です。実際の手続きは通信会社・銀行・現地警察の最新案内に従ってください。地域差の情報はIssue / PRで歓迎します。

---

## リンク

同じ作者の姉妹サイト、相互リンク（リポジトリ作成順）:

- [ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/) — 本当の休日を評価する企業評価
- [Dating Data Fact-Check](https://dujeongil-galaxy.github.io/dating-data-factcheck/) — 出会いデータの事実確認と詐欺防止ガイド
- [Why I Like Korea](https://dujeongil-galaxy.github.io/why-i-like-korea/) — 猫、優しさ、そして冷静な愛着
- [Putian Hospital List](https://dujeongil-galaxy.github.io/putian-hospital-list/) — 受診前に調べられる公開データ一覧
- [ETC Fees, Compared](https://dujeongil-galaxy.github.io/etc-fee-comparison/) — 自動車メーカーのETC・運転支援料金比較
- [Chengdu Metro: 16 Years](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/) — 一路線が758kmへ、可視化
- [Do Crabs Feel Pain?](https://dujeongil-galaxy.github.io/crab-pain/) — 甲殻類の痛みに関するノート
- [Japan Incident Records](https://dujeongil-galaxy.github.io/jp-attacks/) — 二つの事件の公開記録
- [Tunnel Fire Escape Guide](https://dujeongil-galaxy.github.io/tunnel-fire-escape/) — この話題の1ページ版
- [After the Camps](https://dujeongil-galaxy.github.io/internet-addiction-camps/) — 2016年棗強事件の記録
- [子育て · Switch 返金をめぐる議論](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/) — 貯めた本体を返品された親子の話題
- [Tunnel Fire Escape Simulator](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/) — 火災脱出シミュレーターゲーム
- [Visa/Mastercard Balance Ledger](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/) — クレジットカード明細照合
- [Android Daily Check-in Reminder](https://dujeongil-galaxy.github.io/android-daily-checkin-reminder/) — 毎日チェックインリマインダーアプリ
- [GitHub Tutorial](https://dujeongil-galaxy.github.io/git-github-tutorial/) — GitとGitHubの入門
- [12321 Complaint Guide](https://dujeongil-galaxy.github.io/12321-complaint-guide/) — 違法・有害オンラインコンテンツ通報ガイド
- [Vehicle Annual Inspection Rights Guide](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/) — 車検維権ガイド
- [Nanjing 223 High-rise Fire](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/) — 南京高層火災記録
- [Investment Formulas](https://dujeongil-galaxy.github.io/investment-formulas/) — 投資公式と計算

## ライセンス

[MIT](LICENSE)

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
