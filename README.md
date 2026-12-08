# Caveman (Ultra Token Saver)

AI エージェント / LLM の出力トークン消費を最大約 **80%** 削減するための超圧縮レスポンスルール＆スキルです（日本語最適化・デフォルト強度: **Ultra**）。

**Antigravity (`agy`) / Claude Code / OpenAI Codex / OpenCode / Gemini CLI / ChatGPT / Claude Web** など、ツールやモデルを問わず利用できます。

---

## 出力例

- **通常:**
  > ご確認ありがとうございます。原因を調査したところ、`app.ts`の42行目でnull参照が発生していました。以下のように修正しましたのでご確認ください。
- **Caveman (`ultra`):**
  > `原因: null参照 (app.ts:42) → 修正: ?.追加 → テスト✓`

## 特徴

- **Ultra モード（デフォルト）**: 敬語・挨拶・前置き・冗長な助詞を削り、キーワード・体言止め・箇条書き・記号（`→`, `⇒`, `/`, `×`, `✓`, `:`）のみで応答。
- **シンボル保護（Strict Guards）**: コード、コマンド、ファイルパス、URL、変数・API 名、エラー文、数値は一切省略・改変しません。
- **自動解除（Auto-Clarity）**: セキュリティ警告、削除・本番デプロイ・課金など不可逆操作の確認、曖昧さが事故につながる手順では自動で通常の日本語に戻ります。

## 会話中のモード切り替え

チャットで以下を送るだけで強度を変更できます。

| コマンド | 動作 |
| :--- | :--- |
| `caveman ultra` | 極限圧縮（デフォルト） |
| `caveman full` | 箇条書き＋体言止め（最小限の助詞を維持） |
| `caveman lite` | 前置き・敬語なしの簡潔な短文 |
| `caveman off` / `通常モード` / `原始人解除` | 通常の日本語に一時切り替え |

---

## インストール方法

使い方に合わせて **オンデマンド（スキル）** または **常時適用（ルール）** を選べます。

### 1. 共通スキル導入（Claude Code / Codex / OpenCode / Cursor / Antigravity）

必要なときだけ `/caveman` やチャット指示で呼び出す場合:

```bash
npx skills add sen10f/caveman
```

### 2. Antigravity (`agy`) — 常時適用 + スキル

- **CLI (`agy`) がある場合:**
  ```bash
  agy plugin install https://github.com/sen10f/caveman
  ```
- **手動（macOS / Linux）:**
  ```bash
  git clone https://github.com/sen10f/caveman ~/.gemini/config/plugins/caveman
  ```
- **手動（Windows PowerShell）:**
  ```powershell
  git clone https://github.com/sen10f/caveman "$HOME\.gemini\config\plugins\caveman"
  ```

配置のみで自動認識されます（Customizations 画面から ON / OFF 切替可・再起動不要）。

### 3. Claude Code — 常時適用

`rules/AGENTS.md` を `~/.claude/rules/caveman.md` に配置（既存の `~/.claude/CLAUDE.md` を上書きせずに適用できます）:

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.claude/rules && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md -o ~/.claude/rules/caveman.md
  ```
- **Windows PowerShell:**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.claude\rules" | Out-Null; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md" -OutFile "$HOME\.claude\rules\caveman.md"
  ```

### 4. OpenAI Codex — 常時適用

`rules/AGENTS.md` を `~/.codex/AGENTS.md` に追記:

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.codex && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.codex/AGENTS.md
  ```
- **Windows PowerShell:**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.codex" | Out-Null; Add-Content -Path "$HOME\.codex\AGENTS.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 5. OpenCode — 常時適用

`rules/AGENTS.md` を `~/.config/opencode/AGENTS.md` に追記:

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.config/opencode && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.config/opencode/AGENTS.md
  ```
- **Windows PowerShell:**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.config\opencode" | Out-Null; Add-Content -Path "$HOME\.config\opencode\AGENTS.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 6. Gemini CLI — 常時適用

`rules/AGENTS.md` を `~/.gemini/GEMINI.md` に追記:

- **macOS / Linux:**
  ```bash
  mkdir -p ~/.gemini && curl -fsSL https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md >> ~/.gemini/GEMINI.md
  ```
- **Windows PowerShell:**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.gemini" | Out-Null; Add-Content -Path "$HOME\.gemini\GEMINI.md" -Value (Invoke-RestMethod "https://raw.githubusercontent.com/sen10f/caveman/main/rules/AGENTS.md")
  ```

### 7. ChatGPT / Claude Web / Gemini Gems

[rules/AGENTS.md](./rules/AGENTS.md) の内容を Custom Instructions / Preferences / システムプロンプトへ貼り付けてください。

<details>
<summary>コピペ用プロンプトを開く</summary>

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

## リポジトリ構成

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
