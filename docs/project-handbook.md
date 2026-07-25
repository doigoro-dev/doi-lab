# PROJECT_HANDBOOK.md

# Doi Lab Project Handbook

> Last Updated: 2026-07-25

---

# プロジェクト概要

## プロジェクト名

**Doi Lab**

## 目的

Doi Lab は、趣味で制作した Web アプリやツール、趣味の紹介、開発記録などを公開する個人ポータルサイトである。

特定ジャンルに限定せず、将来的に様々なコンテンツを追加できる拡張性の高いサイトを目指す。

掲載予定コンテンツ例

- Webアプリ
- 趣味（麻雀など）
- 開発記録
- 技術メモ
- 将来的な新しい趣味・制作物

Doi Lab は「作品置き場」ではなく、一つのブランドサイトとして長く育てていく。

---

# ブランドコンセプト

## コンセプト

趣味で制作した Web アプリやツール、開発記録などを公開する個人ポータルサイト。

## ブランドイメージ

- 落ち着き
- ナチュラル
- シンプル
- 信頼感
- 親しみやすさ
- 長く育てる

## デザインテーマ

**図書館 × カフェ × 個人開発**

派手な演出ではなく、

「ゆっくり見たくなるサイト」

を目指す。

---

# 技術スタック

## Frontend

- HTML5
- CSS3
- JavaScript（Vanilla JS）

現時点ではフレームワークは採用しない。

必要になった時点で導入を検討する。

---

## Version Control

- Git
- GitHub

---

## Hosting（予定）

以下のいずれかを採用する。

- Cloudflare Pages（第一候補）
- Vercel

---

## Font

日本語

- Noto Sans JP

英字

- Inter

---

# フォルダ構成

```
doi-lab/
├─ assets/
│   ├─ images/
│   └─ icons/
│
├─ css/
│   └─ style.css
│
├─ docs/
│   ├─ PROJECT_HANDBOOK.md
│   └─ design-guideline.md
│
├─ js/
│   └─ main.js
│
├─ pages/
│   ├─ web-apps.html
│   ├─ hobbies.html
│   ├─ development.html
│   └─ about.html
│
├─ index.html
├─ README.md
└─ .gitignore
```

---

# サイト構成

```
Home
├─ Hero
├─ NEW
├─ おすすめアプリ
├─ カテゴリ
└─ Footer

Webアプリ

趣味

開発

About
```

GitHub はナビゲーションには配置せず、

- 開発ページ
- フッター

に配置する。

---

# デザインガイドライン

## カラーパレット

Primary

```
#3F6B52
```

Background

```
#F5F2EC
```

Surface

```
#FFFFFF
```

Accent

```
#C98B45
```

Text

```
#333333
```

Border

```
#E8E4DE
```

---

## Hero

背景画像は使用しない。

背景は

- 淡いベージュ
- 白

のグラデーションを基本とする。

キャッチコピー

> 学びと趣味を、もっと楽しく。

サブコピー

> 趣味で制作した Web アプリやツール、開発記録などを公開しています。

CTA ボタン

```
Webアプリを見る
```

のみ配置する。

---

## カードデザイン

- 角丸
- 余白を多く取る
- 控えめな影
- シンプルなホバーアニメーション

---

## デザイン方針

以下は採用しない。

- 派手なアニメーション
- 強いコントラスト
- 黒背景
- 色を多用するデザイン
- Hero画像を主役にしたデザイン

---

# 管理対象リポジトリ

各プロジェクトは独立した GitHub Repository として管理する。

| Repository | 役割 | 状態 |
|------------|------|------|
| doi-lab | Doi Lab ポータルサイト | 開発中 |
| mahjong-score-trainer | 麻雀点数計算トレーナー | 公開中（Version 3.0.0） |
| study-adventure（予定） | 自習冒険アプリ | 開発予定 |

## 管理方針

- 各アプリは独立した Repository とする。
- Doi Lab はポータルサイトとして運用する。
- アプリ本体は Doi Lab Repository にコピーしない。
- Doi Lab から公開サイトまたは GitHub Repository へリンクする。

---

# Git 運用

## ブランチ

- main
- feature/*

機能開発は feature ブランチで行う。

完成後は Pull Request を作成し、

main へマージする。

---

## リリース

リリース時は

- Git Tag
- GitHub Releases

を作成する。

main ブランチは常に公開可能な状態を維持する。

---

# 現在のタスク

## Phase 1

Doi Lab Version 1 作成

### 完了

- Repository 作成
- 基本フォルダ構成作成
- HTML テンプレート作成
- CSS テンプレート作成
- JavaScript テンプレート作成
- サイト構成決定
- デザインガイドライン策定

### 次に実施すること

- トップページ作成
    - Header
    - Hero
    - NEW
    - おすすめアプリ
    - カテゴリ
    - Footer

- 共通CSS作成

- レスポンシブ対応

- Webアプリページ作成

- Aboutページ作成

---

# ロードマップ

## Phase 1

Doi Lab Version 1 公開

## Phase 2

麻雀点数計算トレーナー公開ページ追加

## Phase 3

趣味ページ追加

- 麻雀
- 多面待ちBot紹介

## Phase 4

自習冒険アプリ公開

## Phase 5

継続的な拡張

- Webアプリ追加
- 趣味追加
- 開発ブログ
- 更新履歴

---

# 開発方針

優先順位

1. シンプルで分かりやすいUI
2. 保守性
3. デザインの統一感
4. パフォーマンス
5. 新機能追加

---

## 基本方針

- シンプルな設計を優先する。
- 必要になってから機能を追加する。
- 過度な将来設計は行わない。
- デザインの統一感を重視する。
- 長く保守しやすい構成を維持する。

---

## Doi Lab が目指すもの

> シンプルで、迷わず使え、長く使いたくなるものを目指す。