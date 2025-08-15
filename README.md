# QuizShare (仮) - 講義クイズ共有アプリ

大学の講義内容をクイズ形式で共有し、学生のテスト対策をサポートするためのWebアプリケーションです。

## プロジェクトの目的
講義で学んだ知識をアウトプットする場を提供し、学生同士が協力して学習効率を高めることを目指します。本プロジェクトは、まずMVP（Minimum Viable Product）を開発し、価値検証を行うことを目標とします。

## MVPの主な機能
ユーザー登録なしで、以下の機能を提供します。

- **授業検索機能**: 授業名、コード、曜日時限などからクイズが登録されている授業を検索できる。
- **クイズ作成・編集機能**: 誰でも自由にクイズを作成・編集できる。「N択型」「書き込み型」に対応し、画像も添付可能。
- **クイズ回答機能**: 作成されたクイズに挑戦し、正誤を確認できる。

## 設計ドキュメント
詳細な設計は `docs` ディレクトリにまとめています。

- [**機能要件 (Features)**](./docs/01_FEATURES.md)
- [**データベース設計 (Database)**](./docs/02_DATABASE.md)
- [**画面設計 (Pages/UI)**](./docs/03_PAGES.md)

## 技術スタック

- **フレームワーク**: Next.js (App Router)
- **UI**: Tailwind CSS
- **バックエンド/DB**: Supabase
- **状態管理**: Zustand / Jotai / Recoil (予定)
- **デプロイ先**: Vercel

## ローカル開発環境のセットアップ

1.  **リポジトリをクローン**
    ```bash
    git clone [https://github.com/](https://github.com/)[あなたのユーザー名]/[あなたのリポジトリ名].git
    cd [あなたのリポジトリ名]
    ```

2.  **パッケージをインストール**
    ```bash
    npm install
    # or yarn install
    ```

3.  **.env.localファイルを作成**
    Supabaseプロジェクトから取得した環境変数を設定します。
    ```.env.local
    NEXT_PUBLIC_SUPABASE_URL=YOUR_SUPABASE_URL
    NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
    ```

4.  **開発サーバーを起動**
    ```bash
    npm run dev
    # or yarn dev
    ```

ブラウザで `http://localhost:3000` を開いてください。