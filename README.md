# プライバシーポリシー

**対象**: Chrome拡張機能「ほしい物リスト 合計金額カウンター」
**最終更新**: 2026年8月18日

> このファイルを、GitHub Pages・GitHub Gist・自分のサイトなど、**誰でも見られるHTTPSのURL**に設置し、そのURLをChromeウェブストアの「プライバシー」タブに入力してください。

## 1. 収集する情報

**この拡張機能は、利用者の情報を一切収集しません。**

外部のサーバーへ送信する情報はありません。開発者が利用者のデータを受け取ることはなく、閲覧履歴・購入履歴・氏名・メールアドレス・住所・決済情報などを取得することもありません。アクセス解析ツールや広告の仕組みも組み込んでいません。

## 2. お使いの端末内に保存する情報

利用者の設定を保持するため、以下の情報を **Chromeのローカルストレージ（`chrome.storage.local`）にのみ** 保存します。この情報が端末の外へ出ることはありません。

| 保存する内容 | 目的 |
| --- | --- |
| 合計から除外した商品の識別子と、そのほしい物リストのID | ページを再読み込みしても除外の状態を保つため |
| パネルを閉じているかどうかの状態（true / false） | 次に開いたときも同じ表示状態にするため |

保存されるのはAmazonが各商品に割り当てている識別子（英数字）とリストのIDだけで、商品名・価格・画像などは保存しません。保存件数は直近50リストまでとし、それを超えた分は古いものから自動的に削除されます。

保存したデータは、拡張機能のポップアップにある「**保存データを削除**」ボタン、またはChromeから拡張機能を削除することで、いつでも完全に消去できます。

## 3. 通信について

この拡張機能が行う通信は、利用者が「全件読み込んで再計算」を押したときに、**表示中のAmazonのページと同じドメインに対して、未表示のほしい物リストの続きを取得する**もののみです。これはブラウザで下までスクロールしたときにAmazonが行う読み込みと同じもので、取得した内容は画面上の合計計算にのみ使用します。開発者のサーバーや第三者のサーバーへの通信は一切行いません。

## 4. アクセスする権限とその理由

| 権限 | 用途 |
| --- | --- |
| Amazonのほしい物リストページ（`https://www.amazon.co.jp/hz/wishlist/*` など）へのアクセス | ページ上の価格を読み取り、合計金額のパネルと各商品の除外ボタンを表示するため |
| `storage` | 上記2の設定を端末内に保存するため |
| `activeTab` | ツールバーのアイコンを押したとき、開いているタブがほしい物リストのページかどうかを判定するため |

上記以外のサイトでは、この拡張機能は一切動作しません。

## 5. 外部サイトへのリンク

パネル内に「開発者を支援する」リンク（Ko-fi）を表示しています。これは単なるリンクであり、クリックしない限り通信は発生しません。クリックして遷移した先（ko-fi.com）は第三者のサービスであり、そちらでの情報の取り扱いはKo-fiのプライバシーポリシーに従います。この拡張機能がKo-fiへ利用者の情報を渡すことはありません。

## 6. 第三者への提供

収集する情報がないため、第三者へ提供・販売・共有することはありません。

## 7. Chromeウェブストアの「限定利用（Limited Use）」への準拠

この拡張機能は、Chromeウェブストアのユーザーデータに関するポリシー（Limited Use 要件）を遵守します。取得した情報を、機能の提供以外の目的、広告、信用調査、貸付判断のために使用・転送することはありません。

## 8. お問い合わせ

ご質問やご要望は下記までご連絡ください。

- 連絡先: https://ko-fi.com/tenjodo （ページ内のメッセージ機能からご連絡ください）

---

# Privacy Policy (English)

**Extension**: Wishlist Total Counter
**Last updated**: August 18, 2026

## 1. Information We Collect

**This extension does not collect any user information.** No data is transmitted to any external server. The developer never receives any user data. No analytics or advertising code is included.

## 2. Data Stored on Your Device

To remember your settings, the extension stores the following in Chrome's local storage (`chrome.storage.local`) only. This data never leaves your device.

- Identifiers of the items you excluded from the total, grouped by wishlist ID
- Whether the panel is collapsed (true / false)

Only Amazon's item identifiers and list IDs are stored — never product names, prices, or images. Data for up to 50 lists is retained; older entries are removed automatically. You can erase everything at any time using the "保存データを削除" (Clear stored data) button in the popup, or by uninstalling the extension.

## 3. Network Requests

When you press "load all items", the extension requests the remaining pages of your wishlist **from the same Amazon domain you are already viewing** — the same request your browser makes when you scroll to the bottom of the page. The response is used only to compute the on-screen total. No requests are made to the developer's or any third party's servers.

## 4. Permissions

- Access to Amazon wishlist pages: to read prices and display the total panel and per-item exclude buttons
- `storage`: to save the settings described above on your device
- `activeTab`: to check whether the current tab is a wishlist page when you click the toolbar icon

The extension does not run on any other website.

## 5. External Links

The panel shows a "support the developer" link (Ko-fi). It is a plain link; no request is made unless you click it. The linked site is a third party and its own privacy policy applies. This extension never passes any user information to Ko-fi.

## 6. Third Parties

No data is collected, therefore nothing is shared, sold, or transferred to third parties.

## 7. Limited Use Compliance

This extension's use of information received from Google APIs and user data adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## 8. Contact

https://ko-fi.com/tenjodo (please use the message feature on the page)
