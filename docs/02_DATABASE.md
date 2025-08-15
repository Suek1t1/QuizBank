# 2. データベース設計書 (Supabase)

本プロジェクトで使用するSupabaseのテーブル構造を定義します。

### ■ テーブル間の関係 (リレーション)

-   **`lectures` (授業) 対 `quizzes` (クイズ)**
    -   1つの授業には、複数のクイズが登録されます。（一対多）
-   **`quizzes` (クイズ) 対 `choices` (選択肢)**
    -   1つの「N択型」クイズには、複数の選択肢が登録されます。（一対多）

---

### ■ テーブル定義

#### 1. `lectures` (授業) テーブル
授業の基本情報を格納します。

| カラム名 | データ型 | 制約など | 説明 |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | **主キー** (自動生成) | 一意なID |
| `created_at` | `timestamp` | 自動生成 | 作成日時 |
| `name` | `text` | Not Null | 授業名 |
| `code` | `text` | Unique, Not Null | 授業コード |
| `professor` | `text` | | 教授名 |
| `day_of_week` | `text` | | 曜日 (例: "金曜日") |
| `period` | `integer` | | 時限 (例: 3) |

<br>

#### 2. `quizzes` (クイズ) テーブル
作成されたクイズの本体を格納します。

| カラム名 | データ型 | 制約など | 説明 |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | **主キー** (自動生成) | 一意なID |
| `created_at` | `timestamp` | 自動生成 | 作成日時 |
| `lecture_id` | `uuid` | **外部キー** (`lectures.id`) | 関連する授業のID |
| `question` | `text` | Not Null | 問題文 |
| `image_url` | `text` | Nullable | 画像のURL (Supabase Storage) |
| `quiz_type` | `text` | Not Null | "N択型" or "書き込み型" |
| `answer_text` | `text` | Nullable | **書き込み型**の答え |
| `commentary` | `text` | Nullable | 解説文 |

<br>

#### 3. `choices` (N択型の選択肢) テーブル
「N択型」クイズの選択肢のみを格納します。

| カラム名 | データ型 | 制約など | 説明 |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | **主キー** (自動生成) | 一意なID |
| `quiz_id` | `uuid` | **外部キー** (`quizzes.id`) | 関連するクイズのID |
| `choice_text` | `text` | Not Null | 選択肢のテキスト |
| `is_correct` | `boolean` | Not Null, Default `false` | この選択肢が正解かどうか |

---

### ■ Supabase Storage (ファイルストレージ)

-   **バケット名**: `quiz_images`
-   **用途**: クイズに添付される画像を保存します。
-   **ルール**:
    -   誰でも画像を読み取り可能にします。
    -   ファイルサイズの上限を2MB程度に設定します。