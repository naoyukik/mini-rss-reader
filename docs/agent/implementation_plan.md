# Cloudflare Angular RSS Reader Implementation Plan

## Goal Description
Cloudflare Pages上で動作する、ミニマムかつ堅牢なRSSリーダーを構築する。
フロントエンドに **Angular**、バックエンドAPIに **Hono**、データベースに **Cloudflare D1 (SQLite)** を採用する。
これにより、型安全性の確保、明確な責務の分離、およびCloudflareのエッジネットワークを活かした高パフォーマンスを実現する。

## User Review Required
> [!IMPORTANT]
> **Angularのサーバー機能とHonoの役割について**
> Angular（特にv17以降）はSSR（サーバーサイドレンダリング）をサポートしているが、これは主に**HTML生成**のための機能であり、データベース操作を含むAPIエンドポイント構築に特化したものではない。
> 本計画では、**APIロジックをHono（Cloudflare Pages Functions）に切り出す**ことで、Next.jsで見られるような「フロントエンドとバックエンドの混在（カオス）」を回避し、クリーンなアーキテクチャを採用する。

## Proposed Changes

### Project Structure
Cloudflare Pagesの標準的な構成に従い、Angularのビルド成果物とFunctionsを統合する。

```
/ (Root)
├── angular.json          # Angular設定
├── package.json          # 依存関係
├── wrangler.toml         # Cloudflare設定 & D1バインディング
├── src/                  # Angular Frontend Source
│   ├── app/
│   │   ├── features/     # 機能別モジュール (Feed, Item)
│   │   ├── core/         # シングルトンサービス (API Client)
│   │   └── shared/       # 共有コンポーネント
│   └── index.html
└── functions/            # Hono Backend Source (Cloudflare Pages Functions)
    ├── index.ts          # API Entry Point (Hono App)
    ├── db/               # D1 Schema & Types
    └── api/              # API Routes
```

### Backend (Hono & D1)
#### [NEW] functions/index.ts
- Honoアプリケーションのエントリーポイント。
- D1へのバインディング (`env.DB`) を設定。
- エラーハンドリングとCORS設定（開発時用）。

#### [NEW] functions/api/feeds.ts
- `GET /api/feeds`: 登録済みRSSフィード一覧の取得。
- `POST /api/feeds`: 新規RSSフィードの登録と解析（URLバリデーション含む）。

#### [NEW] functions/api/items.ts
- `GET /api/items`: フィード記事の取得（ページネーション付き）。

### Frontend (Angular)
#### [NEW] src/app/core/services/api.service.ts
- `HttpClient` をラップし、`/api` エンドポイントとの通信を担当。
- Honoからエクスポートされた型定義（RPC機能活用も検討）またはinterfaceを使用し、型安全性を確保。

#### [NEW] src/app/features/feed/
- Feed一覧表示、追加用コンポーネント。

#### [NEW] src/app/features/item/
- 記事一覧、詳細表示コンポーネント。

## Verification Plan

### Automated Tests
- **Backend**: `vitest` を使用してHonoのAPIロジックを単体テスト（D1のモックを使用）。
- **Frontend**: Angular CLI標準の `ng test` (Karma/Jasmine or Web Test Runner) でコンポーネントテスト。

### Manual Verification
1. **Local Development**:
   - `wrangler pages dev` コマンドを使用し、ローカルでAngularとFunctionsを同時に起動して動作確認。
   - `wrangler d1 execute` でローカルDBにデータ投入・確認。
2. **Production Deploy**:
   - Cloudflare Pagesへのデプロイ後、実際のD1データベースに対する読み書きを確認。
