# Image Generator

記事URLから自動的にセクション分割して、各セクションに対応する画像を生成するWebアプリケーション

## 概要

このプロジェクトは、記事のURLを入力すると、記事の内容を見出しごとにセクション分割し、各セクションに対応する画像をAI（Nano Banana Pro）を使用して自動生成するWebアプリケーションです。

## 主な機能

- **記事URLの入力** - ユーザーが記事のURLを入力
- **自動セクション分割** - 記事の見出しを基準に自動的にセクション分割
- **AI画像生成** - 各セクションの内容に基づいて、Nano Banana Proで画像を生成
- **画像ダウンロード** - 生成された画像を個別または一括でダウンロード
- **複数アスペクト比対応** - 正方形（1:1）と横長（4:3）の画像サイズに対応

## 技術スタック

- **フロントエンド**: React + TypeScript + Vite + TailwindCSS
- **バックエンド**: FastAPI (Python)
- **AI画像生成**: Nano Banana Pro
- **記事抽出**: BeautifulSoup4 + Readability
- **デプロイ**: 未定（Vercel / Railway / AWS等を検討）

## プロジェクト構成

```
image-generator/
├── docs/                  # ドキュメント
│   ├── requirements.md    # 要件定義書
│   ├── technical-design.md # 技術設計書
│   └── roadmap.md         # 実装ロードマップ
├── frontend/              # フロントエンドコード（未実装）
├── backend/               # バックエンドコード（未実装）
├── README.md              # このファイル
└── .gitignore             # Git除外設定
```

## セットアップ

（開発中）

## 使用方法

（開発中）

## ライセンス

（未定）

## 作成者

nagiando-byte

## 開発状況

現在、要件定義と技術設計のフェーズです。
