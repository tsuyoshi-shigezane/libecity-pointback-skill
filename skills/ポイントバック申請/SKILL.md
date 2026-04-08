# リベシティ市場 ポイントバック申請スキル

リベシティ市場（ichiba.libecity.com）での購入後のポイントバックキャンペーン申請を自動化するスキル。
ユーザーが「ポイントバック申請したい」「市場で買い物したので申請」「ichiba point」「ポイントバック祭りに申請」などと言ったときは必ずこのスキルを使うこと。
Chromeブラウザでリベシティのチャットページ・注文ページ・Googleフォームを自動で操作し、申請を完了させる。

## 概要

このスキルは、リベシティ市場（ichiba.libecity.com）での購入後に行う「ポイントバックキャンペーン申請」をChromeブラウザ操作で自動化する。
必要な情報を集め → キャンペーンのGoogleフォームを開き → 各フィールドを入力 → 送信、という一連の作業を担う。

## 事前に確認すること（AskUserQuestionで聞く）

以下の情報をユーザーに確認する。すでに会話中で明示されていれば省略してよい。

- キャンペーン告知のチャットURL（例：https://libecity.com/room_list?room_id=Liberal-City&comment_id=XXXXXXX）
- 注文ページのURL（例：https://ichiba.libecity.com/orders/XXXXXXXXXX）
- 複数商品が同じ出品者から購入されている場合、どの商品で申請するか

## ステップ 1：ユーザー情報を取得する

https://libecity.com/mypage にナビゲートし、ログイン済みのユーザー情報を取得する。

取得する情報：
- ユーザー名（表示名）
- プロフィールURL（https://libecity.com/user_profile/{user_id} 形式）
- メールアドレス（登録メール）

もしマイページからメールアドレスが取得できない場合は、ユーザーに直接確認する。

## ステップ 2：キャンペーンページからフォームURLを取得する

ユーザーが提供したキャンペーン告知のチャットURLにナビゲートする。
ページを読み込んだ後、read_page または get_page_text で申請フォームへのリンクを探す。

フォームリンクの特徴：
- https://libecity.com/mypage/redirect_form?form_url=... という形式
- または直接 https://docs.google.com/forms/... という形式

## ステップ 3：注文ページから商品・出品者情報を取得する

ユーザーが提供した注文ページURL（https://ichiba.libecity.com/orders/XXXXX）にナビゲートする。

取得する情報：
- 商品名
- 商品の個別ページURL（https://ichiba.libecity.com/products/{product_id} 形式）
- 出品者名
- 出品者のリベシティプロフィールURL（https://libecity.com/user_profile/{seller_id} 形式）
- 支払金額
- 支払日（注文日時から取得）

**重要なルール：同じ出品者から複数商品購入した場合**
キャンペーンのルールとして、同一出品者からの購入は1商品のみ申請可能。
複数商品が同じ出品者の場合は、申請する商品をユーザーに確認する（AskUserQuestionを使う）。

## ステップ 4：Googleフォームを開いて入力する

取得したフォームURLにナビゲートする。

入力する項目：

| フィールド | 入力値 |
|-----------|--------|
| メールアドレス | ユーザーのメールアドレス |
| ユーザー名 | リベシティの表示名 |
| プロフィールURL | https://libecity.com/user_profile/{user_id} |
| 利用サービスURL | https://ichiba.libecity.com/products/{product_id} |
| 出品者プロフィールURL | https://libecity.com/user_profile/{seller_id} |
| 支払日 | YYYY-MM-DD 形式 |
| 金額 | 数字のみ（例：4500） |

GoogleフォームはReactベースのため、以下のJavaScript関数で入力する：

```javascript
function setNativeValue(element, value) {
  const nativeInputValueSetter = Object.getOwnPropertyDescriptor(
    window.HTMLInputElement.prototype, 'value'
  ).set;
  nativeInputValueSetter.call(element, value);
  element.dispatchEvent(new Event('input', { bubbles: true }));
  element.dispatchEvent(new Event('change', { bubbles: true }));
}
```

## ステップ 5：フォームを送信する

すべてのフィールドへの入力が完了したら、「送信」ボタンをクリックする。
送信後、確認画面（「申請を受け付けました」などのメッセージ）が表示されることを確認する。

## 完了報告

ユーザーへの報告に含めること：
- 申請した商品名と金額
- 還元予定ポイント数（金額 × キャンペーン還元率）
- 確認メールが送られるメールアドレス
- ポイント付与の目安期間（フォームに記載されていれば）

## エラー時の対処

| 状況 | 対処 |
|------|------|
| フォームリンクが見つからない | キャンペーン記事を再度検索。「申請」「フォーム」「ポイントバック」等で絞り込む |
| 商品ページURLが取得できない | 注文ページのHTML内を検索し /products/ を含むURLを探す |
| マイページのユーザー情報が取得できない | ユーザーに直接確認する |
| フォーム入力値が反映されない | setNativeValue 関数を使い、Reactのイベントを発火させる |
