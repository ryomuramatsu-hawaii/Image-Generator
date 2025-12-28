# 技術設計書：Image Generator

## 1. はじめに

本ドキュメントは、「Image Generator」アプリケーションの技術的なアーキテクチャ、使用する技術スタック、データフロー、およびAPI仕様を定義する。

## 2. システムアーキテクチャ

本システムは、フロントエンドとバックエンドが分離された、モダンなWebアプリケーションアーキテクチャを採用する。

- **フロントエンド**: ユーザーインターフェース（UI）を提供する静的なシングルページアプリケーション（SPA）。
- **バックエンド**: 記事の取得、AI処理、画像生成などのビジネスロジックを担当するRESTful APIサーバー。

この構成により、フロントエンドとバックエンドを独立して開発・デプロイでき、将来的な拡張性や保守性が向上する。

### 2.1. アーキテクチャ図

```mermaid
graph TD
    subgraph User Browser
        A[React Frontend]
    end

    subgraph API Server (e.g., Vercel, Railway)
        B[FastAPI Backend]
    end

    subgraph External Services
        C[Web Scraper Engine]
        D[LLM API for Theme/Genre]
        E[Nano Banana Pro API]
    end

    A -- "1. POST /generate (URL)" --> B
    B -- "2. Fetch Article" --> C
    C -- "3. Return Cleaned Text" --> B
    B -- "4. Analyze Theme (Text)" --> D
    D -- "5. Return Theme" --> B
    B -- "6. Generate Prompts & Request Images" --> E
    E -- "7. Return Image Data" --> B
    B -- "8. Return Image URLs/Data" --> A

    style A fill:#61DAFB,stroke:#000,stroke-width:2px,color:#000
    style B fill:#009688,stroke:#000,stroke-width:2px,color:#fff
    style C fill:#FFC107,stroke:#000,stroke-width:2px,color:#000
    style D fill:#9C27B0,stroke:#000,stroke-width:2px,color:#fff
    style E fill:#FF5722,stroke:#000,stroke-width:2px,color:#fff
```

## 3. 技術スタック

| コンポーネント | 技術 | 理由 |
|:---|:---|:---|
| **フロントエンド** | **React (Vite) + TypeScript** | 高速な開発サイクル、コンポーネントベースのUI構築、型安全性による品質向上。 |
| **UIフレームワーク** | **TailwindCSS** | ユーティリティファーストのアプローチにより、迅速かつ柔軟なスタイリングが可能。 |
| **バックエンド** | **FastAPI (Python)** | 高性能な非同期処理、Pythonの豊富なライブラリ（AI/データ処理）との親和性。 |
| **記事内容抽出** | **BeautifulSoup4, readability-lxml** | HTMLのパースと、記事本文の主要コンテンツをノイズから分離して抽出するのに効果的。 |
| **テーマ・ジャンル判定** | **汎用LLM API (例: Gemini Flash)** | 高速かつ低コストで、記事全体の文脈からテーマやジャンルを判定するのに適している。 |
| **画像生成** | **Nano Banana Pro API** | 要件で指定された高品質な画像生成AI。 |
| **デプロイ環境** | **未定 (Vercel, Railway等を推奨)** | フロントエンドとバックエンドを容易にデプロイでき、個人開発のスケールに適している。 |

## 4. データフローと処理プロセス

ユーザーがURLを入力してから画像が表示されるまでの処理フローは以下の通り。

1.  **URL入力**: ユーザーがフロントエンドで記事のURLを入力し、「生成」ボタンをクリックする。

2.  **APIリクエスト**: フロントエンドはバックエンドの `/api/generate` エンドポイントに、URLをPOSTリクエストで送信する。

3.  **非同期タスク開始**: バックエンドはリクエストを受け取ると、すぐに一意の `task_id` を生成してフロントエンドに返す。同時に、記事の取得から画像生成までの一連の処理をバックグラウンドタスクとして開始する。

4.  **進捗ポーリング**: フロントエンドは受け取った `task_id` を使用して、`/api/status/{task_id}` エンドポイントを定期的に（例：3秒ごと）ポーリングし、進捗状況を確認する。

5.  **記事取得と解析 (バックグラウンド)**:
    a.  バックエンドは指定されたURLのHTMLコンテンツを取得する。
    b.  `readability-lxml` と `BeautifulSoup4` を使用して、広告やサイドバーなどのノイズを除去し、記事の主要なテキストコンテンツ（見出し、段落）を抽出する。

6.  **セクション分割 (バックグラウンド)**:
    a.  抽出したコンテンツを見出し（H1, H2, H3等）を基準にセクションに分割する。
    b.  見出しがない場合は、記事全体を1つのセクションとして扱う。

7.  **テーマ判定 (バックグラウンド)**:
    a.  記事全体のテキストを汎用LLM APIに送信し、テーマとジャンルを判定させる。

8.  **プロンプト生成と画像生成 (バックグラウンド)**:
    a.  各セクションについて、セクションのタイトル、本文、および記事全体のテーマを組み合わせて、Nano Banana Pro API用のプロンプトを生成する。
    b.  生成したプロンプトをNano Banana Pro APIに送信し、画像生成をリクエストする。この処理は、セクションごとに並列で実行される可能性がある。

9.  **結果の保存 (バックグラウンド)**:
    a.  生成された画像データは、一時的にサーバーのメモリまたは一時ファイルシステムに保存される。これらのデータは `task_id` に紐付けられる。

10. **結果取得**: フロントエンドがポーリングした際に、バックエンドがタスクの完了を検知すると、`/api/status/{task_id}` は完了ステータスと、生成された画像のデータ（Base64エンコードされた文字列など）のリストを返す。

11. **結果表示**: フロントエンドは画像データを受け取り、画面に表示する。

12. **ダウンロード**: ユーザーがダウンロードボタンをクリックすると、フロントエンドは画像データをBlobに変換し、ファイルとして保存させる。

### 4.1. シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Scraper
    participant LLM
    participant NanoBananaPro

    User->>Frontend: 1. Input URL & Click Generate
    Frontend->>Backend: 2. POST /api/generate {url}
    Backend-->>Frontend: 3. Response: {task_id}

    loop 4. Poll for status (every 3s)
        Frontend->>Backend: GET /api/status/{task_id}
        alt In Progress
            Backend-->>Frontend: Response: {status: "processing"}
        else Completed
            Backend-->>Frontend: Response: {status: "completed", images: [...]}
            break
        end
    end

    par 5. Scrape & Parse
        Backend->>Scraper: Fetch & Clean(url)
        Scraper-->>Backend: Cleaned Text
    and 6. Analyze Theme
        Backend->>LLM: GetTheme(Full Text)
        LLM-->>Backend: Theme/Genre
    end

    Note over Backend: 7. Split sections & Generate Prompts

    par 8. For each section
        Backend->>NanoBananaPro: GenerateImage(prompt)
        NanoBananaPro-->>Backend: Image Data
    end

    Note over Backend: 9. Store results with task_id

    User->>Frontend: 10. View Images
    User->>Frontend: 11. Click Download
    Frontend->>User: 12. Save Image File
```

## 5. APIエンドポイント仕様

### 5.1. `POST /api/generate`

- **説明**: 画像生成プロセスを開始する。
- **リクエストボディ**:
  ```json
  {
    "url": "string"
  }
  ```
- **レスポンス**:
  ```json
  {
    "task_id": "string"
  }
  ```

### 5.2. `GET /api/status/{task_id}`

- **説明**: 指定されたタスクの現在のステータスと結果を取得する。
- **パスパラメータ**: `task_id` (string)
- **レスポンス (処理中)**:
  ```json
  {
    "status": "processing",
    "message": "Generating images... (3/10)"
  }
  ```
- **レスポンス (完了)**:
  ```json
  {
    "status": "completed",
    "images": [
      {
        "id": "string",
        "data": "string (base64)",
        "error": null
      },
      {
        "id": "string",
        "data": null,
        "error": "Image generation failed"
      }
    ]
  }
  ```
- **レスポンス (エラー)**:
  ```json
  {
    "status": "failed",
    "message": "Article scraping failed."
  }
  ```

## 6. プロジェクト構成

```
/image-generator
├── .git/
├── .gitignore
├── README.md
├── docs/
│   ├── requirements.md
│   └── technical-design.md
├── frontend/               # React + Vite プロジェクト
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
└── backend/                # FastAPI プロジェクト
    ├── app/
    │   ├── __init__.py
    │   ├── main.py         # APIエンドポイント
    │   ├── services/       # ビジネスロジック (scraper, generator)
    │   └── models.py       # Pydanticモデル
    ├── requirements.txt
    └── .env
```
