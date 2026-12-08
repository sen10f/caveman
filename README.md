# Caveman (Ultra Token Saver)

AIエージェント / LLM 出力トークン超圧縮ルール＆スキル（日本語最適化 / デフォルト: **Ultra**）。
敬語・前置き・冗長説明削除 ⇒ 技術精度 100% 維持 × 出力最大 ~80% 削減。

対応: **Antigravity (`agy`)** / **Claude Code** / **OpenAI Codex** / **OpenCode** / **Gemini CLI** / **ChatGPT** / **Claude Web**

---

## 1行比較

- **OFF:** ご確認ありがとうございます。原因を調査したところ、`app.ts`の42行目でnull参照が発生していました。以下のように修正しましたのでご確認ください。
- **ON (`ultra`):** `原因: null参照 (app.ts:42) → 修正: ?.追加 → テスト✓`

---

## 実測比較（Gemini 4 Neon / `debounce` 実装）

### 検証プロンプト
```text
TypeScript で簡易的な `debounce` 関数を実装して、使い方と注意点を教えてください。
```

### 実測結果

| 指標 | 適用なし (OFF) | 適用あり (ON: `ultra`) | 削減率 |
| :--- | ---: | ---: | ---: |
| **全体文字数** | 3,325 文字 | 871 文字 | **-73.8%** |
| **説明文のみ（コード除く）** | 2,019 文字 | 409 文字 | **-79.7%** |
| **行数** | 114 行 | 31 行 | **-72.8%** |
| **実装・注意点網羅** | 100% | 100%（`any` 回避＋6注意点全網羅） | 劣化なし ✓ |

#### 適用あり（ON: `ultra` / 871文字・31行）

````markdown
### 実装
```ts
export function debounce<Args extends unknown[]>(
  fn: (...args: Args) => void,
  waitMs: number,
): (...args: Args) => void {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: Args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), waitMs);
  };
}
```

### 使い方
```ts
const onSearch = debounce((query: string) => {
  console.log("fetch:", query);
}, 300);

onSearch("a");
onSearch("ab"); // 300ms後 "fetch: ab" のみ実行
```

### 注意点
- **タイマー型**: `ReturnType<typeof setTimeout>` → Browser (`number`) / Node (`NodeJS.Timeout`) 両対応
- **`this`非保持**: アロー関数経由 → オブジェクトメソッド渡し時 `fn.bind(obj)` 必要
- **戻り値破棄**: 遅延実行 → 戻り値必要時 `Promise` 化要
- **未実行タイマー残留**: unmount・遷移後発火リスク → 必要時 `cancel()` 追加（`clearTimeout(timer)`）
- **連打時無実行**: trailing edge のみ → 定期実行必要なら `throttle` 使用
- **型制約**: `Args extends unknown[]` → `any` 回避・引数型推論維持
````

#### 適用なし（OFF / 3,325文字・114行）

````markdown
こんにちは！TypeScript での簡易的な `debounce`（デバウンス）関数の実装方法と、その使い方・注意点についてわかりやすく解説します。

---

### 1. TypeScript での簡易 `debounce` 実装

型安全を保ちつつ、ブラウザ環境・Node.js 環境の両方で動作するように `ReturnType<typeof setTimeout>` を使ったシンプルな実装です。

```ts
export function debounce<T extends (...args: unknown[]) => void>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timerId: ReturnType<typeof setTimeout> | undefined;

  return (...args: Parameters<T>) => {
    if (timerId !== undefined) {
      clearTimeout(timerId);
    }

    timerId = setTimeout(() => {
      fn(...args);
    }, delay);
  };
}
```

#### 実装のポイント
- **`<T extends (...args: unknown[]) => void>`**: 引数を受け取る任意の関数をジェネリクスで受け取ります（※引数の型が厳密に定義された関数を渡したい場合は `any[]` を使う方が型推論が通りやすいため、実務では `(...args: any[]) => void` とすることもよくあります）。
- **`Parameters<T>`**: 元の関数 `fn` の引数型をそのまま引き継ぐため、ラップ後の関数を呼び出す際にも型チェックや補完が効きます。
- **`ReturnType<typeof setTimeout>`**: ブラウザ（`number`）と Node.js（`NodeJS.Timeout`）の型定義の違いを吸収できます。

> **補足**: `unknown[]` だと `(query: string) => void` のような具体的な引数型を持つ関数が反変性により代入エラーになる場合があります。実用上は次のように `any[]` を使うのが一般的です。
>
> ```ts
> export function debounce<T extends (...args: any[]) => void>(
>   fn: T,
>   delay: number
> ): (...args: Parameters<T>) => void {
>   let timerId: ReturnType<typeof setTimeout> | undefined;
>
>   return (...args: Parameters<T>) => {
>     if (timerId !== undefined) {
>       clearTimeout(timerId);
>     }
>     timerId = setTimeout(() => {
>       fn(...args);
>     }, delay);
>   };
> }
> ```

---

### 2. 使い方

代表的なユースケースとして、検索ボックスの入力イベントやウィンドウのリサイズイベントでの利用例を紹介します。

```ts
// 検索APIを呼ぶ想定の関数
const search = (keyword: string) => {
  console.log(`検索実行: ${keyword}`);
};

// 最後の呼び出しから 300ms 経過後に実行される関数を作成
const debouncedSearch = debounce(search, 300);

// 連続で呼び出されても、最後の "TypeScript" のみ 300ms 後に実行される
debouncedSearch("T");
debouncedSearch("Type");
debouncedSearch("TypeScript");
```

DOM イベントと組み合わせる例：

```ts
const input = document.querySelector<HTMLInputElement>("#search");

input?.addEventListener("input", (event) => {
  const value = (event.target as HTMLInputElement).value;
  debouncedSearch(value);
});
```

---

### 3. 使用時の注意点

1. **戻り値は取得できない**
   `debounce` された関数は遅延実行されるため、元の関数が戻り値を返していても呼び出し元で直接受け取ることはできません。非同期処理の結果を扱いたい場合は、コールバックや状態更新（React の `setState` など）を関数内で行ってください。

2. **実行されるのは「最後の呼び出しの引数」のみ**
   指定時間内に複数回呼ばれた場合、途中の呼び出しはすべてキャンセルされ、最後の呼び出し時の引数だけが渡されます。

3. **コンポーネント破棄時のタイマー残留（メモリリークや意図しない実行）**
   React や Vue などの UI フレームワークで使用する場合、タイマー待機中にコンポーネントがアンマウントされると、破棄後に処理が走ってしまうことがあります。必要に応じて `cancel()` メソッドを追加するか、`useEffect` のクリーンアップでタイマーを解除できるようにしておくと安全です。

4. **`this` コンテキストの扱い**
   上記のアロー関数実装では、`this` は元の呼び出し元のものが引き継がれません。クラスメソッドなど `this` に依存する関数を渡す場合は、あらかじめ `.bind(this)` するか、アロー関数でラップして渡してください。

5. **`throttle` との使い分け**
   - **`debounce`**: 連続操作が**止まってから**一定時間後に1回だけ実行（検索入力、バリデーションなど）。
   - **`throttle`**: 連続操作中も**一定間隔ごとに**実行（スクロール位置の追従、ドラッグ操作など）。

6. **要件が増えたらライブラリも検討する**
   初回即時実行（`leading` オプション）、最大待機時間（`maxWait`）、`cancel` / `flush` などの高機能が必要になった場合は、自前実装を拡張するよりも `lodash-es`（`lodash.debounce`）などの実績あるライブラリを利用するのもおすすめです。

---

### まとめ

簡易的な `debounce` は `setTimeout` と `clearTimeout` をクロージャで管理するだけで十数行ほどで実装でき、`Parameters<T>` を使うことで TypeScript の型安全性も維持できます。まずはシンプルな実装で用途に合うか試しつつ、キャンセル処理や `leading` 実行などが必要になったタイミングで拡張やライブラリ導入を検討してみてください。

もし React 向けのカスタムフック版（`useDebounce`）や `cancel()` 付き実装も必要でしたら、お気軽にお知らせください！
````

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
