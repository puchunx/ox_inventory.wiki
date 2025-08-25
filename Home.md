# 機能強化版 Ox Inventory

これはOx Inventoryのフォークプロジェクトです。**必ず、Ox Inventoryの[公式ドキュメント](https://overextended.dev/ox_inventory)または、[Community Oxドキュメント](https://coxdocs.dev/ox_inventory)も合わせてご確認ください。**
> [!NOTE]
> **v2.44.6-fork1**以降のバージョンでは、Community Oxフォークの更新内容を統合しています。

## 特徴

### QBCoreのサポート
ox_inventoryの現行バージョンではQBCoreのサポートが廃止されましたが、機能強化版ox_inventoryではQBCoreをサポートします。

### 日本語データファイルの追加
公式から提供される言語データファイルに加え、日本語データファイルを追加しています。設定により簡単に日本語対応が可能です。

### 数量入力ボタン
インベントリ中央のコントロールエリアに、キーボードでの数量入力に加え、一定数量を素早く入力できるボタンを追加しました。

### 所持金表示（ESX・QB・QBXに対応）
プレイヤーインベントリの上部に所持金表示エリアを設けています。表示する資金の種類は管理者により設定することが可能です。

### UIカラー設定
インベントリの背景色、テキストの色などをプレイヤーが自由にカスタマイズすることができるUIカラー設定機能を実装しました。

### サーバーロゴの表示
設定により、インベントリ中央にサーバーロゴ等の画像を表示することができます。



## 導入手順

### 1. 依存関係のインストール

- [oxmysql](https://overextended.dev/oxmysql)
- [ox_lib](https://overextended.dev/ox_lib)

### 2. [リリース版](https://github.com/puchunx/ox_inventory/releases)をダウンロードする、またはソースコードをビルド

```sh
git clone https://github.com/puchunx/ox_inventory.git
cd ox_inventory/web
pnpm i
pnpm build
```

### 3. オプションの依存関係のインストール

これらのリソースは必須ではありませんが、追加の機能を提供します:
- [ox_target](https://overextended.dev/ox_target)


### 4. リソース起動順序を設定

依存関係のエラーを防ぐため、以下の順序でリソースを起動するように設定してください。

```sh
start oxmysql   # this should be one of the first resources
start ox_lib
start framework # フレームワーク名 (i.e. ox_core, es_extended, qbx_core)
start ox_target
start ox_inventory
```

### 5. 設定

リソースの設定は[convars](https://docs.fivem.net/docs/scripting-reference/convars/)で行います。

機能強化版ox_inventoryでは、デフォルトで提供されている[設定](https://overextended.dev/ox_inventory#config)に加え、以下の設定を追加で提供します。

```sh
# Shared
# インベントリのヘッダーに表示する資金のタイプを設定
setr inventory:money ["cash", "bank"]


# Client
# インベントリ中央に表示するロゴのURL
setr inventory:logo ""

# プレイヤーにUIカラー設定を許可するか
setr inventory:customize true
```

## 免責事項

本プログラムの利用により生じた損失や損害について、当方は一切の責任を負いかねます。本プログラムのご利用は、利用者の判断により、自己責任でお願いいたします。

## お問い合わせ

- X: https://x.com/pcmr_sui3