# CustomVillagerTrade - 村人取引カスタマイズ

> ⚠️ **α版（アルファ版）** - このプラグインは現在開発中です。バグが存在する可能性があります。

村人の取引内容をGUIで自由に編集できるプラグインです。

---

## EmeraldBank連携（任意）

**[EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank)** があれば残高での支払いが可能。

- **EmeraldBankあり**: 残高から直接支払い可能
- **EmeraldBankなし**: 通常のアイテム取引のみ

### インストール手順

1. [CustomVillagerTrade](https://github.com/henntekosennsi1-rgb/CustomVillagerTrade/releases) をダウンロード
2. .jarファイルを `plugins` フォルダに配置
3. （任意）[EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank/releases) もインストール
4. サーバーを再起動

---

## 機能

### GUI取引編集
- ドラッグ＆ドロップで簡単設定
- 材料1（必須）、材料2（任意）、結果アイテム

### 村人管理
- 既存村人の登録
- カスタム村人のスポーン
- スポーンエッグへのクローン

### レベルシステム
- 取引回数でレベルアップ
- レベルアップ条件: 10回取引
- 最大レベル: 5

---

## コマンド

| コマンド | 説明 |
|---------|------|
| `/vtrade edit` | 取引を編集（村人を見て実行） |
| `/vtrade register <名前>` | 村人を登録 |
| `/vtrade spawn <プリセット>` | 村人をスポーン |
| `/vtrade clone` | 設定をスポーンエッグにコピー |
| `/vtrade list` | 登録済み村人一覧 |
| `/vtrade preset` | プリセット管理 |
| `/vtrade reload` | 設定再読み込み |
| `/vtrade help` | ヘルプ表示 |

**エイリアス:** `/villagertrade`, `/cvt`

---

## 使い方

### 1. 村人を登録
```
村人を見る → /vtrade register 武器屋
```

### 2. 取引を編集
```
村人を見る → /vtrade edit → GUIが開く
```

### 3. GUIでの設定
| スロット | 内容 |
|---------|------|
| 左 | 材料1（必須） |
| 中央 | 材料2（任意） |
| 右 | 結果（必須） |

アイテムをドラッグ＆ドロップで配置

---

## 権限

| 権限 | 説明 | デフォルト |
|------|------|-----------|
| `customvillagertrade.admin` | 全機能 | op |
| `customvillagertrade.edit` | 取引編集 | op |
| `customvillagertrade.spawn` | スポーン | op |
| `customvillagertrade.use` | 取引利用 | true |

---

## 設定（config.yml）
```yaml
# 言語
language: ja

# レベルシステム
villager:
  level-system: true
  level-up-trades: 10
  max-level: 5

# 取引設定
trade:
  sound: true
  particle: true
  statistics: true

# EmeraldBank連携
emeraldbank:
  enabled: true
  allow-balance-payment: true
```

---

## 動作環境

- Spigot/Paper 1.21.x
- Java 17以上
- （任意）[EmeraldBank](https://github.com/henntekosennsi1-rgb/EmeraldBank)

## コミュニティ

**Discord:** https://discord.gg/zYY55dzhjd

## ライセンス

All Rights Reserved
