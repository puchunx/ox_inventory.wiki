# 導入手順

## 1. 依存関係のインストール

- [oxmysql](https://overextended.dev/oxmysql)
- [ox_lib](https://overextended.dev/ox_lib)

## 2. [リリース版](https://github.com/puchunx/ox_inventory/releases)をダウンロードする、またはソースコードをビルド

```sh
git clone https://github.com/puchunx/ox_inventory.git
cd ox_inventory/web
pnpm i
pnpm build
```

## 3. オプションの依存関係のインストール

これらのリソースは必須ではありませんが、追加の機能を提供します:
- [ox_target](https://overextended.dev/ox_target)


## 4. リソース起動順序を設定

依存関係のエラーを防ぐため、以下の順序でリソースを起動するように設定してください。

```sh
start oxmysql   # this should be one of the first resources
start ox_lib
start framework # フレームワーク名 (i.e. ox_core, es_extended, qbx_core)
start ox_target
start ox_inventory
```

## 5. 設定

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