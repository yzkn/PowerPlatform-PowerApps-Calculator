# PowerPlatform-PowerApps-Calculator

---

Power Apps で実装した電卓アプリ

![電卓](Images/calculator.png)

## 2つのパッケージの違い

このリポジトリには、別々に動作する 2つのアプリがあります。通常は `Hodokubo` を使用してください。

| 項目 | Hodokubo (本体) | Meisei (IFrame version) |
| --- | --- | --- |
| パッケージ | [Solutions/Hodokubo_1_1_0_0.zip](Solutions/Hodokubo_1_1_0_0.zip) | [Solutions/Meisei_1_0_0_0.zip](Solutions/Meisei_1_0_0_0.zip) |
| アプリの名前 | `Hodokubo` | `Calc` |
| 計算の処理 | アプリの数式で計算する | 外部の Web ページ `https://calculator.apps.chrome/` を画面に埋め込む |
| 機能 | 四則演算、百分率、符号の反転、計算の履歴 | 埋め込んだ Web ページの機能 (関数電卓など) |
| 画面 | スマートフォン用の縦向き | タブレット用の横向き |
| カスタムコントロール | 使用しない | [VinnyDyn/Iframe4Canvas](https://github.com/VinnyDyn/Iframe4Canvas) を使用する |
| 使用する条件 | なし | 環境でキャンバスアプリのコードコンポーネントが有効であること。Web ページに接続でき、その Web ページが埋め込みを許可していること |
| 画面の画像 | 上の画像 | [Images/App02.png](Images/App02.png) |

- `Hodokubo`: 電卓を使う場合や、数式での計算の実装を参考にする場合に選択します。
- `Meisei`: 外部の Web ページをキャンバスアプリに埋め込む例として参考にする場合に選択します。計算の内容を、アプリのほかの処理に渡すことはできません。

バージョン 1.1.0.0 の改善は、`Hodokubo` だけに加えました。`Meisei` は変更していません。

## 導入

1. [Solutions/Hodokubo_1_1_0_0.zip](Solutions/Hodokubo_1_1_0_0.zip) をインポートします。
2. アプリ `Hodokubo` をユーザーに共有します。

接続と Dataverse のテーブルは使用しません。

## Hodokubo の使い方

| ボタン | 動作 |
| --- | --- |
| `+` `-` `*` `/` | 演算子を選択する。続けて別の演算子を選択すると、計算せずに演算子だけが変わる |
| `=` | 計算する。次に数字を選択すると、新しい計算を始める |
| `%` | 表示中の値を 100 で割る |
| `+/-` | 表示中の値の符号を反転する |
| `C` | 入力中の値だけを 0 に戻す |
| `AC` | 計算を最初からやり直す。履歴は残る |

- 計算の履歴は、新しいものから 4 件まで画面の上部に表示されます。アプリを閉じると消えます。
- 入力できるのは 12 桁までです。
- 計算の結果は、整数部と小数部を合わせて 12 桁、小数部は 10 桁までに丸めて、桁区切りを付けて表示します。続けて計算するときは、丸める前の値を使用します。
- 1 兆以上の値は、`4E+22` のような指数で表示します。
- 0 で割ったときと、10 の 100 乗以上になったときは、「エラー」と表示します。数字か `AC` を選択すると、新しい計算を始められます。

## Hodokubo の実装

| 場所 | 内容 |
| --- | --- |
| `App.Formulas` の `calculatedValue` | 四則演算 |
| `App.Formulas` の `calculationFailed` | エラーの条件 |
| `App.Formulas` の `formattedValues` | 丸めと桁区切り |
| 非表示のボタン `calcBtn` の `OnSelect` | 演算子と `=` の共通の処理 |

ソースは [Solutions/src](Solutions/src) にあります。以前のバージョンは [Solutions/Hodokubo_1_0_0_0.zip](Solutions/Hodokubo_1_0_0_0.zip)、その画面は [Images/App01.png](Images/App01.png) です。

### 1.0.0.0 からの変更点

- 演算子のボタンごとに繰り返していた計算を、1 か所にまとめました。
- 0 で割ったときに「エラー」と表示します。
- 小数の誤差を表示しないように丸め、桁区切りを付けました。
- 計算中の式と、計算の履歴を表示します。
- `=` の直後に数字を選択すると、結果の末尾に数字が付く不具合を修正しました。
- 演算子を続けて選択すると、重ねて計算される不具合を修正しました。
- 演算子の直後に `.` を選択すると、前の値の末尾に付く不具合を修正しました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
