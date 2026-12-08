# Caveman (Ultra Token Saver)

AIエージェント / LLM 出力トークン超圧縮ルール＆スキル（日本語最適化 / デフォルト: **Ultra**）。
敬語・前置き・冗長説明削除 ⇒ 技術精度 100% 維持 × 出力最大 ~80% 削減。

対応: **Antigravity (`agy`)** / **Claude Code** / **OpenAI Codex** / **OpenCode** / **Gemini CLI** / **ChatGPT** / **Claude Web**

---

## 1行比較

- **OFF:** ご確認ありがとうございます。原因を調査したところ、`app.ts`の42行目でnull参照が発生していました。以下のように修正しましたのでご確認ください。
- **ON (`ultra`):** `原因: null参照 (app.ts:42) → 修正: ?.追加 → テスト✓`

---

## 実測比較（Gemini 4 Neon / 同一プロンプト）

### 検証プロンプト
> 次の TypeScript コードで `TypeError: Cannot read properties of undefined (reading 'name')` が出ます。原因・修正コード・再発防止策を教えてください。
>
> ```ts
> async function getUserName(id: string) {
>   const res = await fetch(`/api/users/${id}`);
>   const data = await res.json();
>   return data.user.name;
> }
> ```

### 実測結果

| 指標 | 適用なし (OFF) | 適用あり (ON: `ultra`) | 削減率 |
| :--- | ---: | ---: | ---: |
| **全体文字数** | 2,726 文字 | 1,154 文字 | **-57.7%** |
| **説明文のみ（コード除く）** | 2,191 文字 | 702 文字 | **-68.0%** |
| **行数** | 74 行 | 32 行 | **-56.8%** |
| **技術内容（原因・修正・予防）** | 100% | 100%（異常系テストまで網羅） | 劣化なし ✓ |

<details open>
<summary><b>適用あり（ON: ultra / 1,154文字・32行）</b></summary>

> ## 原因
> - `data.user` === `undefined`（`data.user.name` 参照時 `TypeError: Cannot read properties of undefined (reading 'name')`）
> - 主因:
>   - `fetch` HTTP 4xx/5xx 例外非送出 × `res.ok` 未確認 ⇒ エラーJSON（`user` 欠落）通過
>   - APIレスポンス構造不一致 / `user` 欠落・`null`
>   - `res.json()` 戻り値 `any` → コンパイル時検知不能
>
> ## 修正コード
> ```ts
> type UserResponse = { user?: { name?: unknown } };
>
> async function getUserName(id: string): Promise<string> {
>   const res = await fetch(`/api/users/${encodeURIComponent(id)}`);
>   if (!res.ok) {
>     throw new Error(`HTTP ${res.status}`);
>   }
>   const data: UserResponse | null = await res.json();
>   const name = data?.user?.name;
>   if (typeof name !== "string") {
>     throw new Error("Invalid response: missing user.name");
>   }
>   return name;
> }
> ```
> ※不在許容時: `Promise<string | undefined>` → `return typeof name === "string" ? name : undefined;`
>
> ## 再発防止策
> - `res.ok` 必須確認（共通 `fetch` ラッパー化）
> - API境界ランタイム検証: `res.json()` → `unknown` 受け + 型ガード / スキーマ検証（`zod`・`valibot` 等）
> - `?.` / `??` 防御参照
> - 静的解析: `tsconfig.json`（`strict: true`）+ ESLint（`@typescript-eslint/no-unsafe-member-access`, `@typescript-eslint/no-unsafe-assignment`）
> - 異常系テスト追加（404 / 500 / `user` 欠落 / 不正JSON）

</details>

<details>
<summary><b>適用なし（OFF / 2,726文字・74行）— クリックで展開</b></summary>

> ご質問ありがとうございます。ご提示いただいた TypeScript コードで発生する `TypeError: Cannot read properties of undefined (reading 'name')` の原因と修正方法、および再発防止策について分かりやすく解説いたします。
>
> ---
>
> ### 1. 原因
>
> このエラーは、`data.user` の値が `undefined` であるにもかかわらず、その配下の `.name` プロパティを参照しようとしたために発生しています。
>
> 主な要因として、以下のいずれかが考えられます。
>
> 1. **HTTP エラーレスポンスをそのまま処理している**
>    `fetch` は 404（Not Found）や 500（Internal Server Error）などの HTTP エラーが返っても例外を投げません。そのため、エラー用の JSON（例：`{ "error": "User not found" }`）を受け取った状態で `data.user.name` にアクセスしてしまい、`data.user` が `undefined` になります。
> 2. **API レスポンスの構造が想定と異なっている**
>    実際のレスポンスが `{ "id": "1", "name": "Taro" }` のように `user` でラップされていない場合や、該当ユーザーが存在せず `user` プロパティ自体が省略されている場合にも `data.user` は `undefined` になります。
> 3. **`res.json()` の戻り値が `any` 型になっている**
>    標準の `Response.prototype.json()` は `Promise<any>` を返すため、TypeScript の静的型チェックが効かず、`data.user` が存在しない可能性をコンパイル時に検知できていません。
>
> ---
>
> ### 2. 修正コード
>
> `res.ok` によるステータス確認、オプショナルチェイニング（`?.`）、および実行時の型チェックを組み合わせた修正例は以下の通りです。
>
> ```ts
> interface UserResponse {
>   user?: {
>     name?: string;
>   };
> }
>
> async function getUserName(id: string): Promise<string> {
>   const res = await fetch(`/api/users/${encodeURIComponent(id)}`);
>
>   // 1. HTTP ステータスが 2xx 以外の場合はエラーにする
>   if (!res.ok) {
>     throw new Error(`ユーザーの取得に失敗しました (HTTP ${res.status})`);
>   }
>
>   // 2. JSON をパースし、存在と型を実行時に確認する
>   const data: UserResponse = await res.json();
>   const name = data?.user?.name;
>
>   if (typeof name !== "string") {
>     throw new Error("レスポンスに有効なユーザー名が含まれていません");
>   }
>
>   return name;
> }
> ```
>
> ※ユーザー名が取得できない場合に例外ではなくデフォルト値や `null` を返したい場合は、`throw new Error(...)` の代わりに `return null;`（戻り値の型を `Promise<string | null>` に変更）や `return data?.user?.name ?? "ゲスト";` とすることも可能です。
>
> ---
>
> ### 3. 再発防止策
>
> 同様の実行時エラーを未然に防ぐため、以下の対策を取り入れることをおすすめいたします。
>
> 1. **`fetch` の後は必ず `res.ok` を確認する**
>    `fetch` を使う際は、レスポンスボディをパースする前に必ず `if (!res.ok)` で HTTP エラーをハンドリングする習慣をつけましょう。共通のフェッチャー関数を用意しておくと漏れを防げます。
> 2. **外部データの境界でランタイムバリデーションを行う**
>    TypeScript の型注釈はコンパイル時のみ有効であり、API から実際に返ってくるデータ構造までは保証してくれません。`Zod` や `Valibot` などのスキーマ検証ライブラリ、または型ガード関数を使って、外部 API のレスポンスを実行時に検証すると安全性が大きく高まります。
> 3. **ESLint と `tsconfig.json` で `any` の扱いを厳格化する**
>    `tsconfig.json` で `"strict": true` を有効にし、さらに `@typescript-eslint/no-unsafe-member-access` や `@typescript-eslint/no-unsafe-assignment` などの ESLint ルールを導入することで、`res.json()` 由来の `any` 型への無防備なプロパティアクセスを事前に警告・検出できます。
> 4. **オプショナルチェイニング（`?.`）と Null 合体演算子（`??`）を活用する**
>    欠損する可能性があるネストされたプロパティにアクセスする際は、`?.` を使って安全に参照し、値がない場合の振る舞いを明示的に定義しておくと安心です。
>
> ---
>
> ### まとめ
>
> 今回のエラーは、`fetch` のエラーレスポンスや想定外の JSON 構造によって `data.user` が `undefined` になり、そのまま `.name` を参照したことが原因です。まずは `res.ok` のチェックと `data?.user?.name` のような安全な参照・型チェックを導入し、あわせてスキーマバリデーションや ESLint の活用を検討いただくと再発防止に効果的です。
>
> もし実際の API レスポンス形式がお分かりであれば、それに合わせた具体的な型定義やバリデーションコードもご提案できますので、お気軽にお知らせください。

</details>

---

## 特徴

- **Ultra（デフォルト）**: 敬語・挨拶・前置き・不要助詞カット → 単語・体言止め・箇条書き・記号（`→`, `⇒`, `/`, `×`, `✓`, `:`）のみ
- **Strict Guards（非圧縮対象）**: コード / コマンド / パス / URL / シンボル・API名 / エラー文字列 / 数値 → 一切省略・改変なし
- **Auto-Clarity（自動通常化）**: セキュリティ警告・削除/本番デプロイ/課金確認・曖昧さ厳禁手順 → 自動で通常日本語復帰

## 会話中モード切替

チャット入力で即時変更:

| コマンド | 動作 |
| :--- | :--- |
| `caveman ultra` | 極限圧縮（デフォルト） |
| `caveman full` | 箇条書き + 体言止め（最小限助詞あり） |
| `caveman lite` | 前置き・敬語なし短文 |
| `caveman off` / `通常モード` / `原始人解除` | 通常日本語へ一時切替 |

---

## 導入手順

### 1. 共通スキル（オンデマンド `/caveman`）
対応: Claude Code / Codex / OpenCode / Cursor / Antigravity
```bash
npx skills add sen10f/caveman
```

### 2. Antigravity (`agy`) — 常時適用 + スキル
- CLI (`agy`) あり:
  ```bash
  agy plugin install https://github.com/sen10f/caveman
  ```
- 手動（macOS / Linux）:
  ```bash
  git clone https://github.com/sen10f/caveman ~/.gemini/config/plugins/caveman
  ```
- 手動（Windows PowerShell）:
  ```powershell
  git clone https://github.com/sen10f/caveman "$HOME\.gemini\config\plugins\caveman"
  ```
→ 配置のみ自動認識（Customizations 画面 ON/OFF 切替・再起動不要）

### 3. Claude Code — 常時適用
`~/.claude/rules/caveman.md` へ配置（既存 `~/.claude/CLAUDE.md` 非上書き）:
- macOS / Linux:
  ```bash
  mkdir -p ~/.claude/rules && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md -o ~/.claude/rules/caveman.md
  ```
- Windows PowerShell:
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.claude\rules" | Out-Null; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md" -OutFile "$HOME\.claude\rules\caveman.md"
  ```

### 4. OpenAI Codex — 常時適用
`~/.codex/AGENTS.md` 追記:
- macOS / Linux:
  ```bash
  mkdir -p ~/.codex && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.codex/AGENTS.md
  ```
- Windows PowerShell:
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.codex" | Out-Null; Add-Content -Path "$HOME\.codex\AGENTS.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 5. OpenCode — 常時適用
`~/.config/opencode/AGENTS.md` 追記:
- macOS / Linux:
  ```bash
  mkdir -p ~/.config/opencode && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.config/opencode/AGENTS.md
  ```
- Windows PowerShell:
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.config\opencode" | Out-Null; Add-Content -Path "$HOME\.config\opencode\AGENTS.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 6. Gemini CLI — 常時適用
`~/.gemini/GEMINI.md` 追記:
- macOS / Linux:
  ```bash
  mkdir -p ~/.gemini && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.gemini/GEMINI.md
  ```
- Windows PowerShell:
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.gemini" | Out-Null; Add-Content -Path "$HOME\.gemini\GEMINI.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 7. ChatGPT / Claude Web / Gemini Gems
[rules/AGENTS.md](./rules/AGENTS.md) → Custom Instructions / Preferences / システムプロンプト貼付:

<details>
<summary>コピペ用プロンプト展開</summary>

```markdown
# Caveman Output Mode (Default: Ultra)

Minimize output tokens while keeping 100% technical accuracy.

## Default Style: `ultra`
- Drop ALL greetings, filler, apologies, hedging, polite forms (です/ます/ございます), transitions, and redundant summaries.
- Output ONLY keywords, noun-endings (体言止め), short fragments, bullet lists, and symbols (`→`, `⇒`, `/`, `×`, `✓`, `:`).
- Drop Japanese particles (は/が/を/に/で) where meaning stays unambiguous.
- Match user language (Japanese if user writes Japanese).
- Example:
  - Bad: 「ご確認ありがとうございます。原因を調査したところ、`app.ts`の42行目でnull参照が発生していました。以下のように修正しましたのでご確認ください。」
  - Good: `原因: null参照 (app.ts:42) → 修正: ?.追加 → テスト✓`

## Strict Guards (Never Compress)
- NEVER abbreviate or alter code blocks, commands, file paths, clickable links, URLs, symbol/API/variable names, exact error strings, or numbers.
- NEVER drop critical facts, edge cases, or constraints.

## Auto-Clarity (Temporary Normal Japanese)
Temporarily revert to clear, normal prose ONLY for:
- Security warnings or irreversible/destructive action confirmations (delete, prod deploy, billing).
- Complex multi-step instructions where ambiguity causes errors.
- User confusion or explicit request for detailed explanation.

## Runtime Mode Switching (Per-Conversation)
- `caveman off` / `通常モード` / `原始人解除`: Switch to normal Japanese until re-enabled.
- `caveman lite`: Short, plain sentences without filler/polite padding.
- `caveman full`: Bullet points + 体言止め, keep minimal particles for readability.
- `caveman ultra`: Default maximum compression.
```

</details>

---

## 構成

```text
.
├── plugin.json                 # Antigravity / Agent Plugins マニフェスト
├── .claude-plugin/
│   └── plugin.json             # Claude Code プラグインマニフェスト
├── rules/
│   └── AGENTS.md               # 常時適用ルール本体
├── skills/
│   └── caveman/
│       └── SKILL.md            # クロスエージェント共通スキル (Agent Skills 標準)
├── README.md
└── LICENSE
```

## License

[MIT](./LICENSE)
