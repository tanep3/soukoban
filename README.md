# 「倉庫番」状態遷移バージョン

「処理を書く」のではなく、

**構造と状態遷移を記述する**

というテーマで実装した倉庫番です。

⚠ 注意

これは「効率の良い倉庫番」ではありません。

状態遷移設計を学ぶための実験プロジェクトです。

---

## 概要

一般的な倉庫番は、

```text
入力
↓
if文
↓
プレイヤー移動
↓
箱移動
```

という手続き型の実装になります。

本プロジェクトでは発想を変え、

```text
GameState
↓
Rule
↓
Transition
↓
GameState'
```

という状態遷移モデルで実装しています。

---

## 設計目標

このプロジェクトは以下の設計思想の実験として作成されています。

* Immutable State（イミュータブル状態）
* Single Responsibility Principle（単一責務）
* Structure over Procedure（処理より構造）
* State Transition Modeling（状態遷移モデリング）
* Lazy Evaluation（遅延評価）
* Transition Generation（状態遷移関数の生成）

---

## アーキテクチャ

### GameState

世界の状態を保持します。

GameState自身は移動処理や描画処理を持ちません。

---

### WorldQuery

GameStateを観測します。

```python
query.is_passable(...)
query.occupant_at(...)
```

のような問い合わせのみを担当します。

---

### Rule

ルールを表します。

重要なのは、

**ルールは状態を書き換えません。**

ルールは可能な状態遷移を生成するだけです。

---

### Transition

```python
GameState -> GameState
```

を表す関数です。

プレイヤーを直接移動するのではなく、

「世界を別の世界へ変換する関数」

として表現しています。

---

### TransitionGenerator

ルール群から可能な状態遷移を遅延生成します。

```python
yield transition
```

によって必要になった時だけ生成されます。

---

### GameEngine

ゲーム全体のオーケストレーションを担当します。

```text
Rule
↓
Transition
↓
Apply
```

を接続するだけです。

---

## なぜこんな設計なのか？

通常のゲーム実装では、

```python
if player_can_move:
    move_player()

if block_can_move:
    move_block()
```

のように処理を直接記述します。

これはシンプルですが、

機能が増えると条件分岐が複雑になります。

本プロジェクトでは、

```text
今何をするか
```

ではなく、

```text
世界がどう変化しうるか
```

を記述することを目指しました。

---

## 普通の倉庫番との比較

一般的な実装

```text
入力
↓
判定
↓
座標変更
```

本プロジェクト

```text
世界
↓
ルール
↓
状態遷移関数
↓
新しい世界
```

---

## この設計が向いているもの

* 倉庫番
* マッチ3パズル
* ターン制ゲーム
* シミュレーション
* AI探索
* 状態空間探索
* 自動テスト

特に複数の状態遷移が連続するゲームとの相性が良いです。

---

## ライセンス

MIT License

自由に利用・改変・再配布できます。

---

## Author

Tane Channel Technology

YouTube:
たねちゃんねる【テクノロジー】

X:
@tanep3
